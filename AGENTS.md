# Repository instructions for agents

This is a public repository for homelab architecture and reusable infrastructure automation. Read the root [README](README.md), [configuration conventions](docs/configuration.md) and the relevant architecture documents before changing files. Check the current branch and repository state instead of relying on an earlier description of the project.

## Scope and documentation

- Keep changes limited to the requested task. Preserve existing infrastructure and working configurations.
- Write architecture documentation for readers who want to understand how the components work together and why the design was chosen. Match the existing documentation style and use Mermaid for diagrams where useful.
- Distinguish implemented, verified and planned functionality. Do not claim that a test passed or an integration is complete without evidence. Avoid specific calendar dates in README files.
- Update related architecture references and the implementation roadmap when a change affects them. Do not modify the live homelab, run mutating playbooks or perform destructive operations without separate authorization.

## Public repository security

Treat every branch, commit, pull request, issue, workflow log and attachment in this repository as public, including those that will never be merged.

- Never publish actual credentials, private keys, tokens, recovery codes, encryption keys, private inventories, infrastructure state, configuration exports, customer data or sensitive command output.
- Use illustrative deployment values consistent with the existing examples. Exclude actual private network addresses, device identifiers, account and bucket names, and deployment-specific export paths. Review diagrams, examples, diffs, commit messages and pull request descriptions as well as file contents.
- Keep live configuration in ignored local files or a separate secure store as described in [configuration conventions](docs/configuration.md). Do not rely on .gitignore to protect a file that is already tracked.
- Review all outgoing changes for both secrets and non-secret sensitive infrastructure information before any write to GitHub. Secret scanning cannot replace this review.

## Contribution workflow

Follow the six-stage implementation lifecycle and contribution paths in [configuration conventions](docs/configuration.md). Operational implementation, homelab testing and private review precede an independent public contribution. Review and merge the public pull request after applicable checks pass before proceeding to the next implementation stage. Never import private commits, branches, tags, pull request history or unreviewed deployment files.

For a local checkout, create a feature branch from current main, enable the tracked Gitleaks hook, implement and test the changes, review the staged diff and commit through the hook before pushing.

For an authorized GitHub connector or API contribution, limit changes to sanitized documentation and illustrative configuration that can be reviewed without accessing a live deployment. Prepare and inspect the entire proposed change before creating commits on a feature branch. Run available checks before publication and report which checks could not run. GitHub API commits do not run the local pre-commit hook. Confirm GitHub Secret Protection and Push Protection remain enabled; do not bypass a push-protection finding.

Both paths require a pull request into main and a successful required Gitleaks CI check on the current pull request revision before merging. Inspect the pull request diff, confirm that only intended files changed, and resolve any required checks or review requirements. Merge only when authorized and GitHub permits it under the active ruleset.

Do not push directly to main, force-push, disable scanning, bypass hooks or branch protection, or weaken a ruleset to complete a task. If a check fails or cannot be verified, stop the merge and report the blocker. Never claim that a local hook executed for an API commit.

## Validation

Use tests appropriate to the change. For documentation, check relative links, Mermaid syntax, formatting and consistency with the repository's public configuration conventions. For infrastructure code, use syntax checks, inventory validation and non-mutating tests where available before considering live execution. Do not test against the example inventory as if it were a live deployment.

Report the branch, pull request, changed files, test results and any remaining limitations. Do not include secret values or live deployment details in the report.
