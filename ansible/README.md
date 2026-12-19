# Ansible

I run Ansible from Linux or WSL outside the cluster so I can still reach the surviving hosts during maintenance. It uses SSH and the hosts' Python interpreters. Run these commands from `ansible/` so Ansible finds [ansible.cfg](ansible.cfg). There is no default inventory.

## Set up the controller

Install uv and OpenSSH. Use the [locked dependencies](uv.lock) for consistent behavior across workstations. Inspect the example inventory offline.

```bash
uv python install 3.13
uv sync --locked
uv lock --check
uv run --locked ansible --version
uv run --locked ansible-inventory -i inventories/example/hosts.yml --graph
```

**Never run remote tasks against the example.** Copy the entire directory once so the group and host settings travel with it. If `local` already exists, review the files there. Check that Git ignores them before editing.

```bash
umask 077
test -e inventories/local || cp -R inventories/example inventories/local
git check-ignore -v inventories/local/hosts.yml
```

| Edit the local copy of | What to replace |
| --- | --- |
| [hosts.yml](inventories/example/hosts.yml) | Set `cluster_name`, the SSH key path, one seed and two joiners. Match the inventory names to the hosts' short names. Use `ansible_host` for management and `corosync_address` for transport. All six addresses must be distinct. |
| [group_vars/proxmox.yml](inventories/example/group_vars/proxmox.yml) | Set the administrator's /32, management ports as strings and firewall policy. Set the NAS address, export, storage ID and locally supported mount option. Keep content limited to `iso` and `vztmpl`. |
| Same group file | Match `maintenance_local_storage_ids`, `maintenance_pbs_storage_id` and `maintenance_pbs_host` to actual storage and the PBS VM's host. Check `health_thin_pool` and `health_nvme_device` on each node. |
| [host_vars/server.yml](inventories/example/host_vars/server.yml) | Rename for the seed. Replace the Tailscale interface, peer /32 and UDP port. The example peer is a documentation address. Override devices or `health_extra_services` per host where needed. |

The firewall plays assume an emergency Tailscale endpoint on the seed. If your design differs, adapt and review the rules and checks together before staging. Removing the example file alone leaves required variables undefined.

### Establish SSH trust

Use a dedicated, passphrase-protected Ed25519 key. Create it only if needed. Install **only its public half** for root on each host through a trusted console. Preserve existing Proxmox-managed keys. At the console run `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` for the Ed25519 host key. Compare the matching key type and fingerprint during the first interactive SSH connection to each inventory management address.

```bash
mkdir -p -m 700 ~/.ssh
test -e ~/.ssh/proxmox-automation || test -e ~/.ssh/proxmox-automation.pub || \
  ssh-keygen -t ed25519 -a 100 -f ~/.ssh/proxmox-automation
```

Start an agent with `eval "$(ssh-agent -s)"` if needed. Load the key and verify the targets before connecting. Keep strict host checking and batch mode enabled. Leave agent forwarding off.

```bash
ssh-add -t 4h ~/.ssh/proxmox-automation
uv run --locked ansible-inventory -i inventories/local/hosts.yml --graph
uv run --locked ansible-config dump --only-changed
```

Once authorized, confirm that Python runs remotely on all three nodes.

```bash
uv run --locked ansible proxmox -i inventories/local/hosts.yml -m ansible.builtin.ping
```

Expect `pong` on each host. A DSA library deprecation warning can appear even with Ed25519. Investigate any host-key change independently. Unload the key with `ssh-add -d ~/.ssh/proxmox-automation` when finished.

## Check the running cluster

For a configured cluster with PVE firewalls, library and PBS storage active, run these read-only plays without limits or check mode.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/verify_health.yml
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/verify_firewall.yml
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/audit_packages.yml
```

Expect all three nodes with zero changes, failures and unreachable hosts. Review [health thresholds and separate PBS checks](../docs/operations.md). An ad hoc `command` can report `CHANGED` even for a read-only command. Inspect the command, return code and output.

## Choose the right procedure

- [New cluster](../docs/proxmox-setup.md) covers standalone preflight, formation, identity, host firewall and shared storage. Skip completed one-time steps.
- [Operations](../docs/operations.md) covers journals, alerts and rolling maintenance. Planning refreshes APT indexes. Installation targets exactly one host.
- [Backup and recovery](../docs/proxmox-backup-recovery.md) covers scheduled jobs, encrypted exports and isolated restores.

Use [local settings](../docs/configuration.md) and review the selected hosts before every change. Keep command output private.
