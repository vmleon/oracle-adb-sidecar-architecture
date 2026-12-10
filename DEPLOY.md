# Deploy

Zero to a running Live AI Hub on OCI. Every command runs from the repository
root, and every verb is idempotent.

The stack is four compute instances (ops, frontend, backend, databases), an
Autonomous AI Database 26ai, a load balancer and an Object Storage bucket.
Cloud-init runs Ansible locally on each instance until its playbook succeeds;
ops additionally runs Liquibase against all four database engines.

---

## 1. Prerequisites

| Tool                      | Version | Notes                                          |
| ------------------------- | ------- | ---------------------------------------------- |
| OCI tenancy + compartment | —       | See "Tenancy permissions" below                |
| OCI CLI                   | current | `oci setup config` complete (`~/.oci/config`)  |
| Terraform                 | ≥ 1.7   | `oracle/oci` provider, pulled automatically    |
| Java                      | 25      | Builds the backend jar                         |
| Node / npm                | 24 / 11 | Builds the Angular dist                        |
| Python                    | 3.11+   | Runs the CLI                                   |
| SSH keypair               | —       | `~/.ssh/id_ed25519.pub` or `~/.ssh/id_rsa.pub` |

`setup` checks every tool and prints the install command for any that is
missing.

Install the CLI and its dependencies into a virtualenv.

```bash
python3 -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]"
```

Expect: `./manage.py --help` lists seven commands.

### Tenancy permissions

The gateway authenticates to OCI Generative AI and Object Storage as itself,
through a resource principal. No API key or private key enters Terraform,
cloud-init or the database. Terraform creates the dynamic group and policy for
that in the tenancy root ([identity.tf](deploy/terraform/identity.tf)), so the
identity running Terraform needs, besides the usual compartment rights:

```
allow group <your-group> to manage dynamic-groups in tenancy
allow group <your-group> to manage policies in tenancy
```

The dynamic group matches this one database by OCID, so the grant cannot widen
as the compartment fills.

The database caches its resource-principal token for up to two hours, so a new
policy or dynamic group can take that long to take effect. Select AI calls that
fail to authorise right after `provision` usually need only time.

Without those rights, answer no when `setup` asks. Terraform skips both
objects and `provision` prints the statements for an administrator to apply.
Until they exist, every Select AI call fails to authenticate and the vector
index cannot read its bucket.

> The dynamic group is created in the tenancy's default identity domain. For a
> non-default domain, create it there by hand and set
> `create_identity_resources = false`.

---

## 2. `setup`

Check the tools, discover the tenancy, generate `.env` and render
`terraform.tfvars`.

```bash
./manage.py setup
```

The prompts are fuzzy pickers. `setup`:

- reads the profiles from `~/.oci/config`;
- lists the subscribed regions, marks the home region, and offers only the
  regions where OCI Generative AI answers as the GenAI region;
- lists every active compartment as a `Parent/Child` path, for the workload
  and for GenAI;
- generates four passwords (ADB `ADMIN`, Oracle Free, PostgreSQL, MongoDB) on
  the first run and reuses them afterwards.

`--yes` reuses whatever `.env` holds and falls back to the first profile, the
home region and the tenancy root.

Expect: `.env` and `deploy/terraform/terraform.tfvars` (mode `0600`) exist,
and `.env` records `REGION`, `HOME_REGION` and `GENAI_REGION`.

---

## 3. `build`

Build the Spring Boot jar and the Angular dist. Terraform uploads both as
deployment artifacts, so this runs before `provision`.

```bash
./manage.py build
```

Expect: `src/backend/build/libs/backend-1.0.0.jar` and
`src/frontend/dist/frontend/browser/` exist, and the backend tests pass.

---

## 4. `provision`

Run `terraform init` and `terraform apply`, reviewing the plan at the prompt.
Pass `--yes` to auto-approve.

```bash
./manage.py provision
```

Expect 15–20 minutes for the apply, plus a few more before ops finishes
Liquibase.

Expect: `Apply complete`, followed by the `lb_url` and `ops_ssh` outputs.

---

## 5. `deploy`

Copy [database/](database/) to ops and re-run the ops playbook, which
re-applies Liquibase on ADB, Oracle Free and PostgreSQL and re-runs the Mongo
seed. Cloud-init runs this once after `provision`; run it by hand when a
changeset changed or the first run failed.

```bash
./manage.py deploy
```

Expect: `database provisioning re-applied`. If ops has not finished its first
bootstrap, `deploy` copies the files, says so and prints the log to follow.

---

## 6. `status`

Print the load balancer URL, the ops SSH command, the private IPs and the
backend's readiness snapshot.

```bash
./manage.py status
```

Expect: every component `UP` once the ops bootstrap has finished. Open the
load balancer URL and click through the six routes.

A tier is built when `/var/lib/aidatagateway/bootstrap.ok` exists on it. To
watch one that is not there yet, SSH to it and follow the bootstrap log.

```bash
sudo tail -f /var/log/aidatagateway-bootstrap.log
```

Expect: `Bootstrap complete: /var/lib/aidatagateway/bootstrap.ok`.

---

## 7. `reset`

Confirm, then run `deploy`. Pass `--yes` to skip the prompt.

```bash
./manage.py reset
```

Expect: the same output as `deploy`.

---

## 8. `teardown`

Confirm, then run `terraform destroy` and delete the local build output and
Terraform state. `.env` and `terraform.tfvars` are kept, so `build` and
`provision` rebuild the same deployment without a new `setup`.

```bash
./manage.py teardown
```

| Flag      | Effect                                                              |
| --------- | ------------------------------------------------------------------- |
| `--yes`   | Auto-approve the destroy                                            |
| `--purge` | Also delete `.env` and `terraform.tfvars`; the next deploy needs `setup` |

Expect: `Destroy complete`, then the list of removed local paths.

---

## Full rebuild in one paste

The whole lifecycle unattended, reusing the `.env` from an earlier `setup`.

```bash
./manage.py setup --yes && ./manage.py build && ./manage.py provision --yes && ./manage.py status
```

Expect: the readiness snapshot, with components turning `UP` as the ops
bootstrap finishes.

Day-two operations are in [docs/troubleshooting.md](docs/troubleshooting.md).
