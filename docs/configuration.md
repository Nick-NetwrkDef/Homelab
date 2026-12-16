# Configuration conventions

The repository contains reusable infrastructure code, architecture documentation and example configuration. The actual deployment configuration belongs outside the tracked files. Addresses and SSIDs shown in the architecture documentation are illustrative.

## Ansible inventory

The [example inventory](../ansible/inventories/example/hosts.yml) shows how the Proxmox hosts are grouped. Ansible connects to a host using `ansible_host`. The project-specific variable `corosync_address` identifies the intended cluster transport address. The `proxmox_seed` and `proxmox_joiners` groups identify the host that initializes the cluster and the hosts that join it. The `cluster_name` group variable specifies the intended cluster name and must be set in the local inventory.

Use the [Ansible setup instructions](../ansible/README.md) to install the locked dependencies with uv. From the repository root, prepare an ignored local inventory:

```bash
mkdir -p ansible/inventories/local
cp -nR ansible/inventories/example/. ansible/inventories/local/
chmod 600 ansible/inventories/local/hosts.yml
git check-ignore -v ansible/inventories/local/hosts.yml
```

Replace the illustrative host, firewall, NFS, maintenance and health variables with the intended deployment values, set the SSH key path for the operator's own key, and rename the seed's host variable file if its inventory name differs. The copy preserves existing files, so review any existing local overrides. Keep the real inventory, local overrides and SSH credentials outside the tracked files. Never execute automation against the example inventory.

Run Ansible commands from the `ansible/` directory. The project does not select a default inventory, so commands must specify the intended inventory explicitly.

```bash
cd ansible
uv run --locked ansible-inventory -i inventories/local/hosts.yml --graph
```

Inventory parsing does not contact the hosts. The controller, remote execution and read-only preflight have been tested in the homelab. Cluster creation and joining playbooks have passed static checks and were executed successfully in the homelab.

## Preflight execution

Use the [Ansible preflight](../ansible/README.md#cluster-preflight) from the `ansible/` directory against an authorized, ignored local inventory. The playbook assumes the documented three-node topology and network interfaces. Run it in full, review the recap and completion message, and verify the manual prerequisites before cluster creation. Do not use the example inventory for live tasks, restrict the host set, bypass tasks or override variables. Passing preflight does not authorize cluster changes. The standalone preflight is for new cluster formation, not routine health checks of an existing cluster. Keep the actual inventory, guest IDs, command output and validation logs private.

## Cluster-changing execution

The [creation](../ansible/playbooks/create_cluster.yml) and [joining](../ansible/playbooks/join_cluster.yml) playbooks are one-time cluster formation operations that require separate live execution authorization. The creation playbook does not ask for interactive confirmation. The scope assertions reject check mode and host limits when reached, but are not a security boundary against task bypasses or variable overrides.

Use an authorized local inventory and follow the [formation procedure](../ansible/README.md#cluster-formation). The joining play prompts for the API credential rather than storing it in the inventory. Confirm the authentication policy, retain SSH host and TLS certificate verification, and restore any approved temporary authentication exception after the attempt. Keep operational output private and inspect actual cluster state if an operation fails. The homelab cluster is already formed. Do not rerun formation playbooks against it; use read-only status checks instead. See the [cluster validation record](proxmox-cluster-validation.md) for the results.

## Firewall and API configuration

Shared Ansible firewall policy variables belong in the ignored local inventory's `group_vars` directory. Use `host_vars` for exceptions that apply to a particular host. The [example shared policy](../ansible/inventories/example/group_vars/proxmox.yml) and [example seed exceptions](../ansible/inventories/example/host_vars/server.yml) document the input variables without exposing deployment values. Keep actual management sources, overlay addresses and rule exports outside this repository. Review the configured and effective rules before changing the policy.

The [firewall automation design](../ansible/README.md#proxmox-firewall-automation) separates policy staging, controlled single-node activation and read-only verification. Activation requires explicit authorization, independent recovery access and a review of the current cluster and guest state. The cluster-wide switch is a separate operator decision.

For future API provisioning, keep the token secret in a protected credential store. Use the public cluster CA to verify HTTPS on the controller and retain hostname or IP identity verification. Never transfer the CA private key. A read-only token can be used to validate authentication before expanding the permissions needed by infrastructure provisioning. Keep provider state, saved plans and credentials separate from version-controlled configuration.

## Shared NFS storage

The [example Proxmox group variables](../ansible/inventories/example/group_vars/proxmox.yml) define the storage ID, server address, export path, protocol option and permitted content types. Use the intended deployment values in the ignored local inventory and keep actual NAS export settings and network addresses outside the public repository. The initial policy restricts the library to ISO images and LXC templates.

The [registration procedure](../ansible/README.md#shared-nfs-library-registration) validates the full cluster before running one registration command on the seed. It rejects an existing storage ID rather than reconciling it. Changes to registered storage require separate authorization and a review of the storage and guest dependencies.

## Package maintenance configuration

The [example group variables](../ansible/inventories/example/group_vars/proxmox.yml) include required local storage IDs, the PBS storage ID and the inventory hostname of the PBS VM host. Set these and the shared library ID in the ignored local inventory. Keep the actual NFS protocol option, deployment dependencies, backup configuration and operational output private. The NFS protocol field is intentionally empty in the tracked example and must be set before new registration.

Follow the [maintenance procedure](../ansible/README.md#package-maintenance). Use the full cluster for audit and planning, select one node for installation and provide approval only after reviewing the transaction and the manual prerequisites. Reboots, guest changes and recovery require separate operator decisions.

## Logging and health configuration

The [journal retention drop-in](../ansible/files/90-homelab-retention.conf) is a reusable example policy. Review capacity and retention requirements before applying it using the [logging and health procedure](../ansible/README.md#logging-and-health-verification).

The health playbook uses the existing illustrative maintenance and shared-library storage variables, and the example group variables identify the thin pool and NVMe device to verify. Override these values in the ignored local inventory, including per-host device names when necessary. Specify node-specific additional services in local host variables. Keep actual storage identifiers, hardware identifiers, log output and notification destinations outside the repository.

Use the read-only health playbook with the full authorized three-node inventory and verify PBS separately. Applying the logging policy and sending test notifications require separate live authorization.

## Other infrastructure configuration

| Component | Tracked | Local or managed separately |
| --- | --- | --- |
| Ansible | Dependency manifests and lockfiles, configuration, roles, playbooks and example inventories | Actual inventories, private host/group variables and vault passwords |
| OpenTofu | Modules, variable definitions, dependency lock files and example variable files | Actual variable values, state, saved plans and provider credentials |
| Kubernetes | Reusable manifests, network policies and example configuration | Kubeconfigs, private deployment overlays and secret values |
| Applications | Deployment code and example environment files | Actual environment files, tokens and service credentials |
| NAS | Architecture documentation | Actual network and export settings, QTS and firewall configuration exports, backup credentials and encryption recovery information |
| PBS | Reusable recovery procedures and backup policy design | Actual datastore, endpoint and job settings, configuration archives (including encrypted archives), authentication files, credentials and encryption keys |

OpenTofu and Kubernetes configuration examples will be introduced when their implementation defines the required variables and resources. Kubernetes Secret manifests containing real values must not be committed, including values encoded with base64.

The [PBS configuration backup procedure](proxmox-backup-recovery.md#independent-configuration-backup) creates a manually encrypted export after significant changes. Store the archive and checksum outside version control, with independent copies and a passphrase held separately in the credential store. Do not publish encrypted configuration exports, decrypted files, actual backup inventories or raw operational output.

## Credential handling

Use an appropriate credential manager or secrets mechanism for actual credentials. Keep local inventories and other private deployment files backed up securely outside the public repository. Do not store private keys, access tokens or passwords in documentation, command output, issue comments or screenshots.

The [root gitignore](../.gitignore) covers common local configuration and credential paths. It is a guardrail, not an access control or a replacement for reviewing staged changes. Git does not automatically stop tracking a file just because an ignore rule is added later.

Before committing, review the staged file list and diff:

```bash
git status --short
git diff --cached --stat
git diff --cached
```

Secret scanning is a separate control. Before public release, scan the clean repository's complete reachable history and working tree with Gitleaks, then review the files manually for deployment-specific information that a credential scanner may not detect. A public release must not carry the original private repository's commit history, pull requests or other private metadata.

## Contribution workflows

All branches in this repository are public. A pull request and its commits are visible before they are merged, so deployment-specific information must be removed before publication. The [agent instructions](../AGENTS.md) apply these requirements to AI-assisted contributions.

### Implementation lifecycle

Each implementation stage follows the same sequence:

1. Implement the operational code and configuration in the separate private implementation environment.
2. Test the changes against the homelab and verify functionality and security.
3. Review and merge the private pull request.
4. Prepare an independent public contribution from the current public `main`. Compare the tracked file trees so each reusable script and configuration has a public counterpart. Use sanitized documentation and illustrative inputs in place of deployment-specific files; leave credentials, state, raw exports and private operational evidence out of the public tree.
5. Review the public pull request, verify Gitleaks and other applicable checks, and merge after approval.
6. Proceed to the next implementation stage.

The repositories have separate histories and remotes. Never push or merge private history into this repository or automate synchronization between them. Public review includes non-secret deployment information as well as credentials, since a secret scanner cannot identify every detail that should remain private. Live infrastructure changes require separate authorization.

### Local development

1. Start from current `main` and create a feature branch.
2. Enable the tracked Gitleaks hook, implement the changes and run the applicable local tests.
3. Review the staged diff for credentials and deployment-specific information. Commit through the Gitleaks hook.
4. Push the feature branch and open a pull request into `main`.
5. Verify the required Gitleaks check and review the pull request diff before merging.

### GitHub connector and API contributions

An authorized connector may publish sanitized documentation and illustrative configuration directly to a feature branch. This is intended for changes that do not require access to the live infrastructure. API commits do not execute the workstation's pre-commit hook.

1. Read the current repository and prepare the entire proposed change before publishing any of it.
2. Review the proposed changes for credentials and private deployment details. Run available validation checks and identify any checks that could not run.
3. Confirm GitHub Secret Protection and Push Protection are enabled. Create a feature branch from current `main` and commit the reviewed changes through the API. Never bypass a push-protection finding.
4. Open a pull request into `main`, inspect the resulting diff and verify that the required Gitleaks check passes for the current revision.
5. Merge only when authorized and all required checks and reviews have passed.

The connector path does not replace local development for changes that need the workstation's test environment or access to private configuration. Use the local workflow for those changes. Both paths retain the existing branch ruleset and required CI checks. Do not push directly to `main` or disable controls to complete a contribution.

## Secret scanning

Gitleaks checks for credentials before local commits and through GitHub Actions. GitHub Secret Protection and Push Protection provide additional coverage for supported secret patterns. Push protection is not a guarantee that a commit contains no sensitive information, and CI runs after publication to a branch. Manual review remains necessary before any public commit.

### Local pre-commit hook

Install Gitleaks on the development workstation and enable the tracked Git hook:

`git config --local core.hooksPath .githooks`

Verify the hook:

`git hook run pre-commit`

The hook scans staged changes and rejects the commit if Gitleaks detects a secret or cannot complete the scan. Each new clone must enable the hook locally. Local contributors must commit through the hook; the connector path described above is separate and does not execute it.

### Continuous integration

The GitHub Actions secret-scanning workflow runs on pushes and pull requests and can also be triggered manually. It retrieves the complete Git history and scans reachable commits.

The workflow pins the checkout action and verifies the Gitleaks release checksum before execution.

### Handling findings

Investigate findings before committing or merging changes. If an actual credential has been exposed, revoke or rotate it and address any affected Git history.

Secret scanning does not replace manual review of infrastructure configuration or deployment-specific information.
