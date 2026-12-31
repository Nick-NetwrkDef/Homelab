# OpenTofu

Use OpenTofu to define new virtual machines through the Proxmox VE API. OpenTofu owns virtual hardware and the guest lifecycle, cloud-init initializes a new guest, and Ansible configures the operating system and services. Leave existing manually managed guests outside the initial provisioning stacks.

## Organize the project

```text
opentofu/
├── README.md
└── stacks/
    └── sandbox/
        ├── versions.tf
        ├── providers.tf
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        └── .terraform.lock.hcl
```

The sandbox stack is a root module for disposable provisioning tests. Each future stack (such as an automation controller) will be initialized, planned and applied independently, with its own dependency lock file, state object and encryption key. Reusable VM provisioning code will live in a child module under `modules/proxmox-vm/`. Multiple stacks can call the same child module without sharing state.

OpenTofu loads configuration in the root module directory; it does not automatically inherit configuration from parent or sibling directories. Run commands against the intended stack.

| File | Responsibility |
| --- | --- |
| `versions.tf` | OpenTofu compatibility and provider requirements |
| `providers.tf` | Configure the provider |
| `main.tf` | Resources, data sources and child module calls |
| `variables.tf` | Typed inputs, descriptions and validation |
| `outputs.tf` | Useful stack values, including non-secret inputs for Ansible |
| `.terraform.lock.hcl` | Selected provider versions and package checksums |

There are no provisioned resources, infrastructure inputs or outputs in this foundation.

## Install and initialize

| Dependency | Constraint |
| --- | --- |
| OpenTofu | `~> 1.13.12` (1.13.12 or later 1.13 patch releases) |
| BPG Proxmox provider | Exactly `0.127.0` |

Use an administrative workstation independent of the hypervisors. That allows the operator to bootstrap and recover infrastructure even when the cluster is unavailable.

Install a compatible release of [OpenTofu](https://opentofu.org/docs/intro/install/), then run the following from the repository root:

```bash
tofu version
tofu -chdir=opentofu/stacks/sandbox init -backend=false
tofu -chdir=opentofu/stacks/sandbox providers
tofu -chdir=opentofu/stacks/sandbox validate
tofu -chdir=opentofu fmt -check -recursive
```

Use `tofu -chdir=opentofu fmt -recursive` to correct formatting. Initialization installs the provider without configuring a remote backend. Validation checks the configuration's internal consistency; it does not establish that the API is reachable, credentials work or permissions are correct. These checks require no Proxmox credentials and do not deploy a guest.

Version constraints specify acceptable versions. The dependency lock file records the selected provider version and checksums; commit it for each stack and keep the generated `.terraform/` directory out of Git. Upgrade intentionally by reviewing constraints, running `tofu init -upgrade` in the affected stack, reviewing the lock file diff and testing before committing.

## Configure authentication

The BPG provider consumes its own environment variables rather than OpenTofu input variables for authentication. Reserve stack inputs for infrastructure configuration such as CPU, memory, placement and networking.

| Environment variable | Purpose |
| --- | --- |
| `PROXMOX_VE_ENDPOINT` | HTTPS endpoint of the Proxmox API |
| `PROXMOX_VE_API_TOKEN` | Scoped API token for the intended operation |

No live endpoint or credentials are supplied in this repository. When a later authorized operation needs access, replace this illustrative hostname with your own certificate-matching endpoint:

```bash
# Example only; replace with your own trusted endpoint.
export PROXMOX_VE_ENDPOINT="https://pve.example.com:8006/"
```

Read the token from a protected credential store and inject it into the working session. For example, in Bash:

```bash
read -rsp "Proxmox API token: " PROXMOX_VE_API_TOKEN
printf '\n'
export PROXMOX_VE_API_TOKEN
```

Unset the token when finished with `unset PROXMOX_VE_API_TOKEN`. Never put actual credentials in Git, shell history, startup files, command arguments or logs. Environment variables deliver secrets at runtime; they are not a secret store.

Keep TLS verification enabled and use a trusted Proxmox CA. Verify read-only provider connectivity before introducing write access. Use a narrowly scoped identity for provisioning and test both authorized and denied operations.

## Protect state

The sandbox is not yet configured with a remote backend. The next stage connects it to S3 with versioning, native locking and separate KMS-backed OpenTofu state and saved-plan encryption. Do not run `apply` against live infrastructure until the backend and provisioning authorization are established.

Track configuration and dependency lock files only. Keep deployment-specific endpoints, variable values, credentials, state, saved plans and backend identifiers outside this public repository. The [ignore rules](../.gitignore) cover common file patterns, not all sensitive content or arbitrary plan filenames. A variable marked `sensitive` suppresses certain output; it does not encrypt data.

See the [provisioning design](../architecture/provisioning/README.md) for the intended architecture and [configuration conventions](../docs/configuration.md) for repository security.

## References

- [OpenTofu documentation](https://opentofu.org/docs/)
- [Dependency lock files](https://opentofu.org/docs/language/files/dependency-lock/)
- [BPG Proxmox provider v0.127.0](https://search.opentofu.org/provider/bpg/proxmox/v0.127.0)
