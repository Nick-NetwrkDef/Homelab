# Configuration conventions

The repository contains reusable infrastructure code, architecture documentation and example configuration. The actual deployment configuration belongs outside the tracked files. Addresses and SSIDs shown in the architecture documentation are illustrative.

## Ansible inventory

[The example inventory](../ansible/inventories/example/hosts.yml) shows the three Proxmox hosts, their example management addresses (`ansible_host`) and cluster transport addresses (`cluster_ip`). The latter is a project-specific variable intended for the future cluster playbooks.

To prepare a local inventory, run these commands from the repository root:

```bash
mkdir -p ansible/inventories/local
cp -n ansible/inventories/example/hosts.yml ansible/inventories/local/hosts.yml
chmod 600 ansible/inventories/local/hosts.yml
git check-ignore -v ansible/inventories/local/hosts.yml
```

Replace the example addresses with the actual deployment values in the local file. Do not run automation against the example inventory. The local inventory directory is ignored by Git. SSH private keys belong in the operator's SSH directory or a credential manager rather than in either inventory.

Once Ansible is installed, validate the local inventory without contacting the hosts:

```bash
ansible-inventory -i ansible/inventories/local/hosts.yml --graph
```

The inventory is a starting point for Phase 2. Playbooks, host authentication and the full variable contract will be introduced and validated during that phase.

## Other infrastructure configuration

| Component | Tracked | Local or managed separately |
| --- | --- | --- |
| Ansible | Roles, playbooks and example inventories | Actual inventories, private host/group variables and vault passwords |
| OpenTofu | Modules, variable definitions, dependency lock files and example variable files | Actual variable values, state, saved plans and provider credentials |
| Kubernetes | Reusable manifests, network policies and example configuration | Kubeconfigs, private deployment overlays and secret values |
| Applications | Deployment code and example environment files | Actual environment files, tokens and service credentials |
| NAS | Architecture documentation | Actual network and export settings, QTS and firewall configuration exports, backup credentials and encryption recovery information |

OpenTofu and Kubernetes configuration examples will be introduced when their implementation defines the required variables and resources. Kubernetes Secret manifests containing real values must not be committed, including values encoded with base64.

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
