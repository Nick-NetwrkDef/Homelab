# Configuration conventions

Every branch, commit, PR, screenshot and workflow log here is public. Publish reusable code, diagrams and illustrative inputs. Keep deployment values in a secure store or ignored local files, including values that a credential scanner would never flag.

## Where settings live

| Component | Track here | Keep separate |
| --- | --- | --- |
| Ansible | [Example inventory](../ansible/inventories/example/hosts.yml), plays, configuration and dependency locks | Actual inventories, host and group overrides, keys and vault passwords |
| Network and storage | Logical topology, access rules and [recovery instructions](proxmox-backup-recovery.md) | Addresses, export options, endpoint and bucket names, job settings, appliance exports, encrypted archives and checksums |
| OpenTofu | [Stack foundations](../opentofu/README.md), reusable modules, variable definitions, lockfiles and examples | Actual endpoints, credentials, variable values, backend identifiers, state and saved plans |
| Kubernetes and applications | Manifests, policies and environment templates | Kubeconfigs, deployment overlays, environment files and secrets, including base64 values |

Follow [controller setup](../ansible/README.md#set-up-the-controller) to copy the example to `ansible/inventories/local/`. Set the real values only there and keep a protected backup. Store credentials and recovery keys independently. The [ignore rules](../.gitignore) have no effect on files Git already tracks.

Use the [setup guide](proxmox-setup.md) for new deployments and the [operations guide](operations.md) on a running cluster. Live changes, notification tests and restores require their own authorization. Never publish terminal output, identifiers or configuration exports to illustrate a result.

## Contribution workflows

### Implementation lifecycle

1. Build the operational change in a separate private environment.
2. Test the behavior and access controls in the lab.
3. Review and merge the private change.
4. Start independently from current public `main`. Compare file lists to include every reusable playbook, task, template and configuration example. Replace deployment inputs with illustrative values. Review the entire proposed contribution before publication.
5. Inspect the public PR, require successful Gitleaks and other required checks on its current revision, and merge after approval.
6. Continue to the next implementation stage.

Keep remotes and histories independent. Never import private commits, branches, tags, PR history or operational artifacts. Do not automate synchronization. Check diagrams, links, filenames, messages and diffs manually. Follow the [agent instructions](../AGENTS.md) for assisted contributions.

### Local development

Install Gitleaks and enable the [tracked hook](../.githooks/pre-commit) on each clone. From a clean checkout, create a feature branch from current `main`.

```bash
git switch main
git pull --ff-only
git switch -c docs/example-change
git config --local core.hooksPath .githooks
git hook run pre-commit
```

Run the relevant tests, stage only the intended files and inspect the staged content. Scan the working tree and reachable history before release.

```bash
git status --short
git diff --cached --stat
git diff --cached --check
git diff --cached
gitleaks dir --redact=100 .
gitleaks git --redact=100 --log-opts="--all --full-history -m" .
```

Commit through the hook. It checks staged changes and blocks commits when scanning fails. Review the outgoing commits, push only the feature branch and open a PR into `main`.

### GitHub connector and API contributions

An authorized API contribution is limited to sanitized documentation and illustrative configuration that can be reviewed offline. Use local development for work requiring the deployment or workstation test environment. API commits skip the local hook.

1. Read the current public tree. Prepare and inspect the complete change before any write. Run available tests and report limitations.
2. Confirm GitHub Secret Protection and Push Protection are enabled. Commit only reviewed changes to a new branch from current `main`. Never bypass a finding.
3. Open a PR, inspect the resulting diff, confirm the latest Gitleaks result and resolve all required checks and reviews. Merge only when authorized.

## Secret scanning

The [GitHub Actions workflow](../.github/workflows/secret-scan.yml) scans reachable history on pushes, pull requests and manual runs. It pins checkout and checks the Gitleaks download against a known checksum. CI runs after publication, so check for sensitive details before pushing.

Investigate findings first. Revoke or rotate exposed credentials and address affected history. Leave the PR unmerged if a required check fails or cannot be verified. Never push directly to `main`, force-push or bypass hooks, scanning or branch protections.
