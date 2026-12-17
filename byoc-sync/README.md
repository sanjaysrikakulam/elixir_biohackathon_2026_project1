# byoc-sync

Galaxy users who bring their own compute (BYOC) run a Pulsar server and register it in a form in their Galaxy
preferences. byoc-sync reads those forms and opens one pull request per user against your Galaxy playbook repository.
The pull request adds the RabbitMQ account, the Pulsar runner, the TPV destination and the vault password for that
endpoint. An admin reviews and merges it; byoc-sync never deploys anything itself.

## Quick start

**Try it on your machine** (needs `git`, `docker`, `curl`, `openssl`, [uv](https://docs.astral.sh/uv/) and a `python3`
with `requests`). This starts a throw-away Galaxy with test users and does a dry run against a copy of your playbook,
which must have usegalaxy.eu's layout ([details](docs/reference.md#test-environment)):

```bash
scripts/bootstrap ../infrastructure-playbook     # path or URL of your playbook repository
```

**Run it against your real Galaxy** (Python 3.10+, git 2.31+; `--repo-path` must be a clean checkout of the playbook,
and `--github-repo` the same repository as its `origin`; to try publishing, use a clone of your own fork):

```bash
pip install .                         # or: uv pip install .
export GALAXY_API_KEY=...             # Galaxy admin API key
export BYOC_SYNC_VAULT_PASSWORD=...   # playbook vault password

# 1. See what would change; nothing is pushed
byoc-sync --galaxy-url https://galaxy.example.org --site-config my-site.yml --repo-path ~/src/playbook --dry-run

# 2. Open the pull requests
export GITHUB_TOKEN=...
byoc-sync --galaxy-url https://galaxy.example.org --site-config my-site.yml --repo-path ~/src/playbook \
          --github-repo OWNER/playbook
```

The dry run prints one line per user, the diff of every file and the vault changes with masked values:

```
E-MAIL             NAME     ACTION   DETAILS
alice@example.org  alice01  create
carol@example.org  -        invalid  password: must be 10-128 characters, letters and digits only

... (diff of each changed file)
--- a/secret_group_vars/pulsar.yml (ansible vault, decrypted view)
+++ b/secret_group_vars/pulsar.yml (ansible vault, decrypted view)
+ create rabbitmq_password_galaxy_alice01_byoc: ********
```

## Must do (once per Galaxy)

1. **Add the form.** Copy the `byoc_pulsar` section from
   [`galaxy-side/config/user_preferences_byoc.yml`](galaxy-side/config/user_preferences_byoc.yml) into
   `user_preferences_extra_conf.yml`, replace `RABBITMQ_HOST:PORT`, restart Galaxy. Keep the inputs plain (no
   `store: vault`): byoc-sync must read the password ([details](docs/reference.md#form-rules)). What the form accepts: [form rules](docs/reference.md#form-rules).
2. **Have a `pulsar_default` TPV destination** that generated destinations inherit from. Its container volumes may
   only name paths that exist on any Pulsar (job directories and `/cvmfs/data.galaxyproject.org`).
3. **Pick the owner mode** (who owns an endpoint: a Galaxy user, not the `OWNER` in `--github-repo OWNER/REPO`):
   - `owner_key: email` (default): routing by one `users.yml` entry per user. Puts e-mail addresses in the repository.
   - `owner_key: galaxy_id`: no e-mail in the repository. Add the TPV rule
     [`galaxy-side/tpv/byoc_rule.yml`](galaxy-side/tpv/byoc_rule.yml) to your default tool entity and create the owners
     file from [`galaxy-side/byoc_owners.yml`](galaxy-side/byoc_owners.yml). The rule needs TPV 3.x and skips only
     tools tagged `internal`: tag Galaxy's built-in tools (uploads, converters, data sources) or extend the rule, or
     they are sent to the user's Pulsar. Details: [routing-by-user-id.md](docs/routing-by-user-id.md).
4. **Write your site config** (next section).
5. **Open the firewall:** users' Pulsars must reach your RabbitMQ (TLS) and Galaxy (HTTPS).

More on each step (volumes, reachability, tokens, Slurm): [setup notes](docs/reference.md#setup-notes).

## Variables and changes needed

**Secrets** (environment variables; never on the command line):

| Variable                    | What                                                                  | Needed                  |
| --------------------------- | --------------------------------------------------------------------- | ----------------------- |
| `GALAXY_API_KEY`            | Galaxy **admin** API key                                              | always (API source)     |
| `BYOC_SYNC_VAULT_PASSWORD`  | playbook vault password                                               | unless `--vault-password-file` is given |
| `GITHUB_TOKEN`              | token that may push branches and open pull requests on the playbook   | to publish              |
| `BYOC_SYNC_FINGERPRINT_KEY` | any random secret, kept stable; hides e-mails in the request fingerprint ([why](docs/reference.md#pull-requests)) | recommended |

**Site config**: copy [`src/byoc_sync/sites/eu.yml`](src/byoc_sync/sites/eu.yml) (or
[`galaxy-side/site-by-user-id.yml`](galaxy-side/site-by-user-id.yml) for `owner_key: galaxy_id`) and change:

| Key                   | Set it to                                                                              |
| --------------------- | -------------------------------------------------------------------------------------- |
| `base_branch`         | the branch pull requests target (`main`, `master`, ...)                                |
| `site.mq_host`, `site.mq_port` | your RabbitMQ address as Galaxy reaches it                                    |
| `site.galaxy_url`     | your Galaxy URL                                                                        |
| `targets.*.file`      | where your playbook keeps the RabbitMQ users, `job_conf`, TPV destinations, TPV users (or owners file) |
| `targets.*.path`      | the key path of the list or mapping inside that file (e.g. `[rabbitmq_users]`)         |
| `vault.file`          | the vault that holds the RabbitMQ passwords                                            |
| `naming.*`            | only if you want other names than `galaxy_<name>_byoc`, `pulsar_<name>_byoc_tpv`, ...   |

Only some keys are checked when the config is loaded, so try a new config with `--dry-run` first. All keys and checks:
[reference](docs/reference.md#site-configuration).

**Galaxy version:** the API source needs Galaxy 26.1. From 26.2 the API hides password fields; use
`--source gxadmin` (gxadmin on the host with database access through its usual `PG*` variables) instead.

## Set up and deploy

1. Do the [must do](#must-do-once-per-galaxy) steps and merge them into your playbook.
2. Run a `--dry-run` by hand and check the output.
3. Run it on a schedule, without `--allow-delete` at first:
   - **Ansible:** the role [`ansible/roles/byoc_sync`](ansible/roles/byoc_sync/README.md) installs byoc-sync on Rocky
     Linux, AlmaLinux or Ubuntu for an existing system user, writes the secrets, adds a `byoc-sync-run` command and,
     optionally, a cron job. Start from
     [`ansible/example-playbook.yml`](ansible/example-playbook.yml).
   - **CI** (Jenkins, GitHub Actions, ...): check out the playbook into its own directory, `pip install ./byoc-sync`,
     run the publish command above with `--report-json report.json` written outside the checkout. Never run two jobs
     at once.
4. Once the reports look right, add `--allow-delete` so cleared forms and renames remove old entries.
5. On a server with open registration, add `--allow-list FILE` (e-mails or user ids) to limit who gets an endpoint.

**For each pull request:** check that the owner is known and the limits are plausible, merge, then deploy the playbook
as usual (it creates the RabbitMQ user and updates `job_conf` and TPV). The endpoint is used from then on. A pull
request closed without merging is not opened again for the same request. byoc-sync never closes pull requests: close
them by hand when a user clears the form, or renames the endpoint before the first pull request is merged.

## Tell your users

Users set up their Pulsar themselves, for example with [`../pulsar-byoc`](../pulsar-byoc/README.md), or on de.NBI
SimpleVM. Then:

- Their Pulsar logs in to your RabbitMQ as `galaxy_<name>_byoc` (not the plain name), with the form's password, on
  vhost `/pulsar/galaxy_<name>_byoc`.
- If they set the NFS path, their Pulsar must use `<path>/staging`, `<path>/persisted_data` and
  `<path>/var/database/container_cache`.
- Changes apply only after an admin merged and deployed them. A request that breaks a rule is skipped and only the
  admins see why (in the run report), so the form's labels list the rules, including which fields are required.
- With `owner_key: email` their e-mail address is written to the playbook repository. Say so in the form.

## More

- [docs/reference.md](docs/reference.md): actions per user, routing, how files and pull requests are handled, all
  options, the site config, the test environment, development.
- [docs/full-example.md](docs/full-example.md): one request from form to pull request, with the diff of every file.
- [docs/routing-by-user-id.md](docs/routing-by-user-id.md): ownership by Galaxy user id.
