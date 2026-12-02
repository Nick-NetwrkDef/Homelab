# Ansible

Ansible provides a way to operate the homelab from a single control environment. It connects to the Proxmox hosts over SSH and executes tasks using Python on the managed hosts. Ansible itself does not need to be installed on the hypervisors.

The initial implementation focuses on validating the manually configured infrastructure and automating Proxmox cluster formation. Network interfaces, storage and existing workloads are outside the scope of changes made during controller setup.

## Control environment

The controller runs on Linux (WSL is used in the homelab). Keeping it outside the hypervisors allows the operator to use it even if a Proxmox guest or host is unavailable.

The project uses uv to manage an isolated Python 3.13 environment. `pyproject.toml` defines the dependencies, `.python-version` pins the Python release series, and `uv.lock` records the resolved package versions. Ansible Core is pinned to 2.21.7. The project virtual environment is ignored by Git.

With uv installed, run these commands from the `ansible/` directory:

```bash
uv python install 3.13
uv sync --locked
uv lock --check
uv run --locked ansible --version
```

Use `uv run --locked` rather than a standalone Ansible installation for project commands. The locked dependency environment is separate from the system Python installation.

The tested lockfile includes cryptography 51.0.0. Ansible may emit a DSA deprecation warning from its SSH agent implementation. This is a library warning, not an indication that an Ed25519 controller key uses DSA.

## Inventory

The [example inventory](inventories/example/hosts.yml) contains illustrative addresses and SSH settings. It uses three host groups:

- `proxmox`: all managed Proxmox hosts.
- `proxmox_seed`: the initial cluster member.
- `proxmox_joiners`: the hosts that will join the existing cluster.

Ansible connects to each host using `ansible_host`. The custom `corosync_address` variable describes the separate cluster transport address that future playbooks will use.

Inspect the example without connecting to any hosts:

```bash
uv run --locked ansible-inventory -i inventories/example/hosts.yml --graph
```

To prepare a deployment inventory, create a local copy:

```bash
mkdir -p inventories/local
cp -n inventories/example/hosts.yml inventories/local/hosts.yml
chmod 600 inventories/local/hosts.yml
git check-ignore -v inventories/local/hosts.yml
```

Edit the local file to contain the actual hostnames, addresses, groups and SSH identity path. Never run remote tasks against the example inventory, whose addresses are for illustration only. Keep deployment values and credentials outside the tracked files.

## SSH authentication

Use a dedicated Ed25519 key protected by a passphrase. The example key path is `~/.ssh/proxmox-automation`. If a new key is needed, create it under the operator's SSH directory without overwriting an existing identity:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/proxmox-automation
```

Install only the public key through a trusted administrative path. Verify each host's SSH fingerprint independently before trusting it. Cluster administration requires root-level access; the initial example uses root public-key authentication without password authentication. Preserve Proxmox-managed authorized keys and restrict administrative SSH access to authorized operators.

Use an SSH agent so the key can remain passphrase-protected while Ansible runs noninteractively. If no agent is running, start one in the working shell:

```bash
eval "$(ssh-agent -s)"
```

Load the key for the session (adjust the path to match the local inventory):

```bash
ssh-add -t 4h ~/.ssh/proxmox-automation
ssh-add -l
```

The inventory requires SSH host verification and disables agent forwarding. Do not disable these controls to resolve authentication failures. Recheck SSH access after a cluster join, and investigate any changed host key before accepting it.

## Execution

Run commands from the `ansible/` directory so relative paths resolve correctly and Ansible discovers [ansible.cfg](ansible.cfg). No default inventory is defined, so specify the intended inventory for every command.

Validate the local inventory before contacting the hosts:

```bash
uv run --locked ansible-inventory -i inventories/local/hosts.yml --graph
uv run --locked ansible-config dump --only-changed
```

After verifying that the local inventory targets authorized hosts and loading the intended SSH key, test remote Python execution and retrieve Proxmox versions:

```bash
uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.ping

uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command -a "pveversion"
```

The Ansible ping module tests remote module execution, not ICMP connectivity. The command module reports `CHANGED` by default even when the command is read-only. Future preflight tasks will explicitly report whether they change infrastructure.

Unload the key from the agent when finished with administrative work:

```bash
ssh-add -d ~/.ssh/proxmox-automation
```

## Implementation status

The control environment, dependency lockfile, SSH authentication and remote execution have been tested in the homelab. The public inventory is illustrative and contains no live deployment configuration.

Read-only preflight validation is the next stage, followed by cluster creation and node joining. The cluster has not yet been created.

See the [Proxmox architecture](../architecture/proxmox/README.md) for the virtualization and cluster design and the [configuration conventions](../docs/configuration.md) for repository security and contribution requirements.
