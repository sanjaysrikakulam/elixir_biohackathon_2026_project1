# byoc-sync reference

Everything the [README](../README.md) leaves out: how byoc-sync behaves, every option, the site config and the test
environment. A worked example with real output is in [full-example.md](full-example.md); user-id ownership is explained
in [routing-by-user-id.md](routing-by-user-id.md).

- [Setup notes](#setup-notes)
- [Form rules](#form-rules)
- [How it behaves](#how-it-behaves)
- [Options](#options)
- [Site configuration](#site-configuration)
- [Test environment](#test-environment)
- [Development](#development)

## Setup notes

Details for the README's "Must do" and "Set up and deploy" steps.

**Parent destination.** Generated destinations inherit from `pulsar_default` (set in the destination template). It
holds what every Pulsar endpoint shares: `default_file_action: remote_transfer`, `jobs_directory`,
`rewrite_parameters` and the container settings. Volumes of the Galaxy server's own storage make containers fail on a
remote Pulsar with "mount source doesn't exist", so name only portable paths (override the tool defaults if they set
volumes):

```yaml
singularity_volumes: "$job_directory:rw,$tool_directory:ro,$job_directory/outputs:rw,$working_directory:rw,/cvmfs/data.galaxyproject.org:ro"
```

**Job resources.** Each destination passes the job's cores, memory and GPUs to Slurm through
`submit_native_specification`, used by Pulsar's `queued_drmaa` manager and by `queued_cli` from Pulsar 0.16.6 (older
`queued_cli` runs every job with the cluster defaults; a `native_specification` on the Pulsar manager overrides it).
A job that needs GPUs also gets `--gres=gpu:<n>` with the GPU count TPV worked out for the job (after the tool's
limits); the expression looks `gpus` up with `globals().get` because TPV defines it only for tools that ask for GPUs.
HTCondor managers use the inherited `submit_request_cpus`/`submit_request_memory`.

**Reachability.** The runner's `amqp_url` uses `site.mq_host`, the address Galaxy itself uses. The address users
connect to (in the form's description) may differ, for example behind a port forward. Pulsar downloads inputs from and
uploads outputs to `site.galaxy_url`; if uploads stall on a path that drops large packets without the usual "fragmentation needed" reply, set
`net.ipv4.tcp_mtu_probing=1` on the Pulsar host.

**Source.** `--source api` fetches every user (one call each); fine for small and medium servers, slow for 500K+
accounts. `--source gxadmin` uses one SQL query and keeps working on Galaxy 26.2+, which hides password fields from
the API. Keep one source per site with `owner_key: galaxy_id`: the API reports encoded ids, gxadmin database ids.

**GitHub token.** Pull requests opened with a GitHub Actions workflow's built-in token do not start other workflows
(such as the playbook's CI), so use a bot or GitHub App token. The token is only given to git for
`https://github.com/` remotes; an SSH `origin` uses the host's own SSH keys, and GitHub Enterprise hosts get no token.

**The `owner_key: galaxy_id` TPV rule** ([`galaxy-side/tpv/byoc_rule.yml`](../galaxy-side/tpv/byoc_rule.yml))
hard-codes the form section (`byoc_pulsar|username`) and the tag suffix (`-byoc-pulsar`), and lower-cases the name. If
you change `section` or `naming.tag`, edit the rule too. A user who types `Alice01` is reported `invalid` by
byoc-sync, but the rule still sends their jobs to the endpoint `alice01`, whose owner guard refuses them.

**Python dependencies** (installed by `pip install .`): BioBlend, PyGithub, GitPython, ruamel.yaml, Jinja2, requests
and ansible-core (for its vault implementation).

**Jenkins** (usegalaxy.eu's production job, not for trying byoc-sync; set `options { disableConcurrentBuilds() }` on the pipeline):

```groovy
stage('BYOC sync') {
  environment {
    GALAXY_API_KEY = credentials('galaxy-admin-api-key')
    GITHUB_TOKEN = credentials('playbook-pr-token')
    BYOC_SYNC_VAULT_PASSWORD = credentials('playbook-vault-password')
    BYOC_SYNC_FINGERPRINT_KEY = credentials('byoc-sync-fingerprint-key')
  }
  steps {
    dir('playbook') {
      git url: 'https://github.com/usegalaxy-eu/infrastructure-playbook.git', branch: 'master'
    }
    sh '''
      pip install --quiet ./byoc-sync
      byoc-sync --galaxy-url https://usegalaxy.eu --repo-path playbook \
                --github-repo usegalaxy-eu/infrastructure-playbook --report-json byoc-report.json
    '''
  }
  post { always { archiveArtifacts artifacts: 'byoc-report.json', allowEmptyArchive: true } }
}
```

## Form rules

What byoc-sync accepts. Galaxy checks none of it, so a request that breaks a rule becomes `invalid`: nothing is
published, existing entries stay, and only the admins see the reason in the run report (validation errors name the
form field, e.g. `username`). The form's labels are the users' only guide.

| Field                | Required | Rule                                                                                             |
| -------------------- | -------- | ------------------------------------------------------------------------------------------------ |
| `username` (name)    | yes      | 3-32 characters: lowercase letters, digits, `_`; starts with a letter; no `__`; not ending in `_` or `_byoc` |
| `password`           | yes      | 10-128 characters, letters and digits only                                                        |
| `max_accepted_cores` | yes      | whole number, 1-1024                                                                              |
| `max_accepted_mem`   | yes      | GB, 0.1-16384                                                                                     |
| `min_accepted_gpus`  | no       | whole number, 0-64, not more than the maximum; empty or 0: no minimum (jobs without GPUs are accepted) |
| `max_accepted_gpus`  | no       | whole number, 0-64; empty or 0: no GPUs                                                           |
| `nfs_path`           | no       | absolute path, see below                                                                          |

- Numbers must be plain decimals (`8`, `31.5`).
- `nfs_path`: letters, digits, `.`, `_`, `-` and `/`, at most 255 characters, not `/` itself, no `//`, `.` or `..`
  parts; a trailing `/` is dropped. If set, the endpoint uses `<nfs_path>/staging` (jobs), `<nfs_path>/persisted_data`
  and `<nfs_path>/var/database/container_cache` (`SINGULARITY_CACHEDIR`). If empty, the `pulsar_default` settings
  apply (on usegalaxy.eu the same three folders under `/data/share`). byoc-sync does not judge where the share lives
  (a system folder such as `/var` is accepted): the path is only used on the user's own Pulsar, never on the Galaxy
  server. Reviewers see it in the diff (`jobs_directory`, `persistence_directory`, `SINGULARITY_CACHEDIR`).
- The inputs must be plain: if any input of the section in the playbook's `user_preferences_file` uses
  `store: vault`, the run stops with an error (exit 1).

## How it behaves

### Actions per user

Every user who filled in the form, and every existing BYOC entry, gets one action per run:

| Action                               | When                                                                                                   | Changes                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| `create`                             | valid request for a name nobody owns                                                                   | all files and the vault                           |
| `update`                             | the owner changed limits, NFS path or password                                                         | only what changed (a password: only the vault)    |
| `noop`                               | nothing changed                                                                                        | none                                              |
| `delete`                             | owner cleared the form or the account is deleted (confirmed by a direct lookup), with `--allow-delete` | entries removed                                   |
| `pending-delete`                     | the same without `--allow-delete`, or the scan was incomplete                                          | none                                              |
| `rename` / `rename-deferred`         | owner chose a new name; applied only with `--allow-delete`                                             | old entries replaced                              |
| `invalid`                            | the form fails validation, or the e-mail cannot be used as a TPV key                                   | none; existing entries stay                       |
| `conflict`                           | name owned by someone else, claimed twice, taken by a hand-written entry, or hand-edited beyond repair | none                                              |
| `needs-human`                        | the owner's account no longer resolves (e-mail changed or purged) and nobody proved ownership           | none                                              |
| `skipped-inactive`                   | account not activated                                                                                  | none                                              |
| `not-allowed`                        | not on `--allow-list`                                                                                  | none                                              |
| `unreadable` / `password-unreadable` | the user's data could not be read, or Galaxy hid the password (26.2+)                                  | none                                              |

### Ownership

Ownership lives in the playbook: in the `users.yml` rule (`owner_key: email`) or the owners file (`galaxy_id`). If a
different user claims a name whose owner no longer exists, the entries move only if that user presents the password
stored in the vault. Removal is never inferred from a user missing in a scan: byoc-sync looks the owner up and only
plans a removal when Galaxy confirms the form is empty or the account is deleted.

### Routing

Each generated destination requires the tag `<name-dash>-byoc-pulsar` (the name with `-` for `_`), which only the
owner's jobs get, and an owner guard refuses every job of another user. Selecting the tag by other means therefore lets
nobody else in.

- **`owner_key: email`, default:** the user's `users.yml` rule _prefers_ the tag and ranks the endpoint first. Jobs
  that fit go there; jobs that are too big, need GPUs it does not offer, or need Galaxy-internal or interactive
  destinations run on the server's own destinations.
- **`owner_key: email`, `--no-fallback`:** the rule _requires_ the tag for every job the endpoint could run at all;
  jobs that are too big fail with a TPV job mapping error instead of falling back.
- **`owner_key: galaxy_id`:** the fixed TPV rule _requires_ the tag for all of the owner's jobs except those tagged
  `internal`. Jobs that do not fit the endpoint fail. `--no-fallback` has no effect.

The `users.yml` entry is keyed by the plain e-mail, like hand-written entries, and the owner guard compares the exact
e-mail, so nobody else can run jobs on an endpoint.

**Known gap with `owner_key: email`.** TPV reads `users.yml` keys as regular expressions that only have to match the
start of an address, and applies every key that matches. When one address is a prefix of another (`carol@uni.ac` and
`carol@uni.ac.uk`), or differs only where the key has a `.` (`john.smith@` also matches `john_smith@`), the second
user inherits the first user's rule. By default that pulls some of their jobs towards a destination that refuses them,
and they run elsewhere; with `--no-fallback` all their jobs fail. Check new keys against existing ones when reviewing.
Anchored, escaped keys (`'^alice@example\.org$'`) would remove this (future todo). Addresses containing regular
expression operators (`+ ? * | ^ $`, e.g. `bob+lab@uni.org`) would not match their own key, so such users are reported
as `invalid`. `owner_key: galaxy_id` does not have this gap.

The e-mail routing (default and `--no-fallback`) is tested against usegalaxy.eu's real, rendered TPV configuration
(`tests/tpv`, skipped unless `BYOC_EU_TPV_DIR` is set; see [Development](#development)). The `owner_key: galaxy_id`
rule is tested with stand-in TPV objects only (`tests/test_owner_by_galaxy_id.py`).

### Editing files

The playbook is maintained by many people, so byoc-sync never re-serialises a file. It hides Jinja markup so templates
parse as YAML without moving any line, finds the exact lines of each BYOC entry, inserts, replaces or deletes only
those lines, and re-parses the result to check that nothing else changed. Everything outside the BYOC entries stays
byte for byte as it was.

- Inside its own entries it updates value by value, so keys and list items added by hand stay. Exception:
  `submit_native_specification`, which byoc-sync manages like the limits (a hand edit, say adding `--partition`, is
  overwritten on the next run; other hand-added `params` stay).
- Hand-added keys block automatic removal: deleting such a RabbitMQ, runner or destination entry becomes a `conflict`
  ("contains entries byoc-sync did not write; remove it by hand"). In `users.yml` only byoc-sync's rule is removed.
- An entry rewritten in a way that cannot be edited line by line (for example flow style) becomes a `conflict`.
- Entries are recognised by their names (`..._byoc`, `byoc-pulsar-...`), not by marker comments. If an admin already
  wrote a `users.yml` entry for the same e-mail, the rule is added to that entry, and removing the endpoint later
  removes only the rule.
- Changing templates or toggling `--no-fallback` changes the rendered entries of every endpoint, so the next run opens
  an `update` pull request for each.

The vault is decrypted in memory with ansible-core, edited the same way and re-encrypted with the same vault id; every
new ciphertext is decrypted again and compared before it is used.

### Pull requests

- byoc-sync never pushes to or commits on the base branch. A push to the base branch is refused and reported as
  `failed` for that user.
- One branch per user (`<name>_byoc_ci`), always a single commit on top of the current base branch, regenerated on
  every run, so pull requests never conflict over the vault. Do not push to these branches. `--single-pr` puts
  everything on `byoc_ci_batch`.
- A rerun with the same data pushes nothing; changed data updates the open pull request.
- A pull request closed without merging is not reopened for the same request (same fingerprint) unless
  `--reopen-rejected` is given; otherwise a scheduled job would reopen it on every run. A new password alone does not
  count as a new request, so a password-only fix after a rejection also needs `--reopen-rejected`.
- byoc-sync never closes pull requests. Close them by hand if a user clears the form, and when a user renames the
  endpoint before the first pull request is merged (if both get merged, the user owns two names and the old one
  becomes `needs-human`).
- Pull request bodies identify users by Galaxy id and name and never contain passwords or e-mail addresses (with
  `owner_key: email` the address is still in the diff: in `users.yml` and in the destination's owner guard).
- Each body carries a fingerprint of the request (action, name, owner, limits; not the password). With
  `BYOC_SYNC_FINGERPRINT_KEY` it is an HMAC; without it a plain hash, against which a guessed e-mail can be checked.
  byoc-sync prints a warning when it publishes without the key. Keep the key stable: a new key changes every
  fingerprint, and rejected pull requests are opened again.
- Pushes use a lease on the inspected branch head; the token reaches git only through environment variables.

Reviewers with the vault password can compare the decrypted vault without writing it to disk; the output shows the
password in clear:

```bash
diff -u <(git show origin/master:secret_group_vars/pulsar.yml | ansible-vault view --vault-password-file FILE -) \
        <(git show origin/alice01_byoc_ci:secret_group_vars/pulsar.yml | ansible-vault view --vault-password-file FILE -)
```

## Options

`byoc-sync --help` lists them. Exactly one of `--repo-path` and `--repo-url` is required.

**Galaxy.** `--concurrency`, `--timeout`, `--retries` and `--max-error-rate` apply to `--source api` only.

- `--source api|gxadmin` (default `api`): where the form data comes from
- `--galaxy-url URL`: Galaxy server; required for `api`; must be `https` unless it is localhost
- `--api-key-env NAME` (default `GALAXY_API_KEY`): variable that holds the admin API key
- `--gxadmin-cmd CMD` (default `gxadmin`): gxadmin command; needs database access from this host (its usual `PG*`
  environment)
- `--concurrency N` (default `16`, at least 1): parallel API requests
- `--timeout SECONDS` (default `30`, at least 0.1): timeout per API request
- `--retries N` (default `3`, 0 or more): retries per failed API request
- `--max-error-rate F` (default `0.01` = 1 %, between 0 and 1): share of users whose requests may fail; above it
  nothing is published (exit 3)

**Playbook repository and GitHub**

- `--repo-path PATH`: work in this clean checkout (ignored files are kept); byoc-sync switches back to its branch at
  the end
- `--repo-url URL`: clone this URL into `--workdir` instead
- `--workdir PATH` (default: a new temporary folder, removed after the run): `--repo-url` is cloned into
  `PATH/clone`, kept after the run and reused next time if the URL is the same
- `--site-config NAME|FILE` (default `eu`): bundled site name or path to a site YAML
- `--base-branch BRANCH` (default from the site config): branch the pull requests target, as it is on `origin`
- `--github-repo OWNER/REPO`: where pull requests are opened; required unless `--dry-run`. It must be the
  repository the checkout's `origin` (or `--repo-url`) points at; byoc-sync stops when they are two different GitHub
  repositories (an origin that is not a github.com URL is not checked)
- `--github-token-env NAME` (default `GITHUB_TOKEN`): variable that holds the GitHub token

**Vault**

- `--vault-file PATH` (default from the site config): vault with the RabbitMQ passwords, relative to the repository
- `--vault-password-file FILE`: file with the vault password; without it the password itself is read from
  `BYOC_SYNC_VAULT_PASSWORD`

**Behaviour**

- `--dry-run`: print the plan and the diff; push nothing
- `--allow-delete`: remove entries of users who cleared the form or were deleted, and apply renames
- `--no-fallback`: strict routing for `owner_key: email` (see [Routing](#routing))
- `--single-pr`: one pull request (branch `byoc_ci_batch`) for all changes
- `--reopen-rejected`: reopen a pull request even if an identical one was closed without merging
- `--allow-list FILE`: only these users may get new endpoints; existing owners are always allowed. One entry per
  line, `#` comments, exact and case-sensitive match. An entry is an e-mail address or a Galaxy user id in the form the
  source reports (encoded for `api`, database id for `gxadmin`).
- `--validate-tpv`, `--tpv-cmd CMD` (default `tpv`): run `tpv lint` on the edited `targets.users` file, also with
  `--dry-run`; a lint failure ends the run with exit 1. Only useful with `owner_key: email` (with `galaxy_id` that
  file is the owners file, not a TPV file)

**Output**

- `--report-json FILE`: machine-readable report (users, actions, changes, published pull requests)
- `-q`, `--quiet`: do not print the diff
- `--version`: print the version and exit

**Exit status:** `0` success; `1` error, nothing published (also a missing required option such as `--github-repo`
or `--galaxy-url`, or an unset secret variable); `2` options argparse rejects (unknown option, bad value, both or
neither of `--repo-path` and `--repo-url`); `3` incomplete scan, or a pull request could not be created or updated.

## Site configuration

```yaml
section: byoc_pulsar # preferences section with the form
user_preferences_file: files/galaxy/config/user_preferences_extra_conf.yml
base_branch: master
templates: eu # bundled template set (src/byoc_sync/templates/eu), or a directory next to this file
owner_key: email # or galaxy_id (then targets.users is the owners file, id: owner_key, template: owner.yml.j2)
site:
  mq_host: mq.galaxyproject.eu # used in the runner's amqp_url
  mq_port: 5671
  galaxy_url: https://usegalaxy.eu
naming: # {x} = the name, {x_dash} = the same with "-" for "_"
  mq_user: galaxy_{x}_byoc
  vhost: /pulsar/galaxy_{x}_byoc
  vault_var: rabbitmq_password_galaxy_{x}_byoc
  runner_id: pulsar_eu_{x}_byoc
  destination_id: pulsar_{x}_byoc_tpv
  tag: "{x_dash}-byoc-pulsar"
  rule_id: byoc-pulsar-{x_dash}
  branch: "{x}_byoc_ci"
targets: # where each entry lives; "path" is the collection inside the file
  mq: { file: group_vars/mq.yml, path: [rabbitmq_users], field: user, id: mq_user,
        template: mq_user.yml.j2, anchor: "^galaxy_" }
  job_conf: { file: templates/galaxy/config/job_conf.yml, path: [galaxy_jobconf, plugins], field: id,
              id: runner_id, template: runner.yml.j2, anchor: "^pulsar_eu_" }
  destinations: { file: files/galaxy/tpv/destinations.yml.j2, path: [destinations], id: destination_id,
                  template: destination.yml.j2, anchor: "^pulsar_" }
  users: { file: files/galaxy/tpv/users.yml, path: [users], id: email_key, template: user.yml.j2, anchor: "$^" }
vault: { file: secret_group_vars/pulsar.yml }
```

- New entries go after the last existing BYOC entry, or else after the last sibling whose id matches `anchor`.
- Templates are Jinja with `[[ ]]` and `[% %]` delimiters, so Ansible's `{{ }}` stays literal. They receive the
  validated request (without the password), the names, `site`, `owner_key` and the owner's e-mail or user id.
- `naming.vault_var` becomes a Jinja variable name in the rendered files (`{{ rabbitmq_password_galaxy_alice01_byoc }}`),
  so it must contain `{x}`, never `{x_dash}` (Jinja reads `-` as a subtraction and the deploy fails with an undefined
  variable), plus a fixed prefix or suffix, and may only use letters, digits and `_`, not starting with a digit.
- `naming.branch` must contain `{x}` or `{x_dash}` exactly once plus a fixed prefix or suffix (`{x}_byoc_ci`,
  `byoc/{x}`), so every user gets their own branch and no name on its own (such as `master`) is ever a branch. The
  fixed part may use lowercase letters, digits, `_`, `-` and `/` (no empty parts).
- The config is refused if `base_branch` or the `--single-pr` branch `byoc_ci_batch` is a branch some valid name
  would get, or shares a path with one (git cannot hold `byoc` and `byoc/alice01` at the same time): for example
  `base_branch: alice01_byoc_ci`, or `base_branch: byoc` with `branch: byoc/{x}`. `--base-branch` is checked the same
  way.
- **Checked when the config is loaded:** the two naming rules above, the branch collisions, `owner_key` and
  `targets.users.id`, and that every naming value is non-empty text. **Not checked until a run plans or renders:** the
  other naming patterns (an `mq_user`, `tag` or `destination_id` without `{x}` would give every user the same id),
  `anchor` regular expressions, template files and the `site` values. Try a new site config with `--dry-run`.

[`tests/fixtures/othersite`](../tests/fixtures/othersite) is a complete example for a deployment with plain YAML files
and different names.

## Test environment

`scripts/bootstrap` (see the README's quick start) sets this up:

1. `.venv` with byoc-sync and its test dependencies;
2. a throw-away Galaxy 26.1 at http://127.0.0.1:8089: PostgreSQL runs in docker (no volumes), Galaxy is cloned into
   `testenv/galaxy` and runs on the host;
3. test users who filled in the form: valid requests, invalid ones and so on (`seed phase2` adds a name owned by
   another user)
   (`testenv/seed_users.py`; every password is `testpass123`);
4. a throw-away copy of your playbook (below), so your repository is never touched;
5. `byoc-sync --dry-run` against it, and the command to run it again.

Needs `git`, `docker`, `curl`, `openssl`, [uv](https://docs.astral.sh/uv/), and a host `python3` with `requests` for
the seeding (or `PYTHON=.venv/bin/python`). The playbook must have usegalaxy.eu's layout (`group_vars/mq.yml`,
`secret_group_vars/pulsar.yml`); the dry run uses `--site-config eu`. The first run takes a while because Galaxy
installs its dependencies.

- Change a user's preferences in that Galaxy, or run `testenv/setup.sh seed phase2` for prepared changes (new limits,
  a new password, a cleared form, a deleted account), and rerun the printed command. Add `--allow-delete` to see
  removals.
- `testenv/setup.sh down` stops Galaxy and removes the database. `scripts/bootstrap --tests-only` only runs the tests.

The playbook copy:

- `testenv/state/demo-origin.git` is a bare clone of the repository you pass in. It stands in for GitHub, so pushes
  land there and nowhere else.
- `testenv/state/demo-playbook` is a checkout of it, on a new branch `byoc-demo` that byoc-sync uses as its base
  branch.
- On `byoc-demo` the real vault (which you cannot decrypt without the real password) is replaced by a dummy one. It
  holds every `rabbitmq_password_*` variable that `group_vars/mq.yml` refers to, each with the value `dummy`, and is
  encrypted with a random password stored in `testenv/state/demo-vault-pass`, so byoc-sync can decrypt and edit it
  like the real one.

`testenv/setup.sh` reads these optional environment variables:

| Variable        | Default                                   | Meaning                                                    |
| --------------- | ----------------------------------------- | ---------------------------------------------------------- |
| `GALAXY_PORT`   | `8089`                                    | port of the test Galaxy (`setup.sh url` prints its URL)    |
| `PG_PORT`       | `55432`                                   | host port of the PostgreSQL container                      |
| `PG_CONTAINER`  | `byoc-sync-pg`                            | name of the PostgreSQL container                           |
| `GALAXY_SOURCE` | `https://github.com/galaxyproject/galaxy` | Galaxy repository to clone                                 |
| `GALAXY_REF`    | `release_26.1`                            | Galaxy branch or tag                                       |
| `ADMIN_KEY`     | `byoc-sync-testenv-admin-key`             | bootstrap API key of the test Galaxy's admin               |
| `PYTHON`        | `python3`                                 | Python that runs `testenv/seed_users.py` (`seed`, `admin-key`) |

## Development

```bash
scripts/bootstrap --tests-only           # .venv and the test suite (about 2 minutes)

# Route jobs through usegalaxy.eu's real TPV configuration, rendered the way the playbook's CI does it:
scripts/render-eu-tpv ../infrastructure-playbook /tmp/eu-tpv --lint
BYOC_EU_TPV_DIR=/tmp/eu-tpv/files/galaxy/tpv .venv/bin/pytest tests/tpv
```

The tests use local stand-ins for Galaxy (`tests/fake_galaxy.py`) and GitHub (`tests/fake_github.py`), a local bare
repository as `origin`, and copies of usegalaxy.eu's files (`tests/fixtures/eu`). `testenv/` is the real Galaxy that
`scripts/bootstrap` starts.
