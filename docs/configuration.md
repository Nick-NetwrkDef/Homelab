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
