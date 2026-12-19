# Build and secure a three-node Proxmox cluster

Use this guide for initial setup. **If the cluster already exists, skip formation.** Use [read-only checks](../ansible/README.md#check-the-running-cluster) on a running system. Inspect any partial configuration before deciding how to recover.

Run controller commands from `ansible/` after [preparing the local inventory and SSH keys](../ansible/README.md). Replace example names and addresses with your own. Keep a console open and authorize each change separately. Run complete plays without check mode, task selection or variable overrides. Only firewall activation below uses a host limit.

## Form the cluster

### Start with three standalone hosts

1. Prepare [the hosts](../architecture/proxmox/README.md#prepare-the-hosts) and [their networks](../architecture/network/README.md#configure-the-networks). Choose the node whose settings and guests you want to retain as seed. Both joiners must be empty because joining replaces their Proxmox configuration.
2. On each host review `chronyc tracking`, `chronyc sources -v`, `systemctl --failed`, `pvesm status`, `qm list` and `pct list`. Record intended guest states privately. Verify [backups and recovery access](proxmox-backup-recovery.md) for existing guests. Check peer SSH on Management, TCP 8006 to the seed and Corosync UDP 5405–5412 between the transport addresses.
3. Review host selection and run the [standalone preflight](../ansible/playbooks/preflight.yml). This step reads state without making repairs.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/preflight.yml --syntax-check
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/preflight.yml --list-hosts
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/preflight.yml
```

Look for `PREFLIGHT PASSED` and a clean recap for localhost and all three hosts. The play checks inventory uniqueness, root access, hostnames, matching PVE builds and kernels, core services, standalone state and empty joiners. It expects /24 addresses on `vmbr0` and `vmbr0.110`, a management default route, direct transport routes, peer pings and management TCP 22. These tests cannot establish sustained link quality or authenticated peer access.

### Create the first member

[Creation](../ansible/playbooks/create_cluster.yml) runs preflight again and calls `pvecm create` with the seed's transport address for Link 0. **It changes the seed without a confirmation prompt.**

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/create_cluster.yml
```

On the seed, check `pvecm status`, `pvecm nodes` and `corosync-cfgtool -s`. Expect the chosen name, one online member with quorum and the correct transport address. Confirm existing guests, storage and a fresh SSH login still work.

### Join the empty nodes

Recheck guest inventories on the joiners. The [join play](../ansible/playbooks/join_cluster.yml) reads the seed's API certificate fingerprint over trusted SSH. Each joiner uses the management API on TCP 8006 and its own transport address for Link 0.

Enter the seed root password only at the hidden prompt. Keep it out of inventory, command arguments and debug logs. The play passes it to `pvecm add` through standard input. It cannot answer an interactive MFA challenge. If required, use a supported interactive join instead. Restore and verify any separately approved temporary authentication exception immediately after the attempt, even on failure. Leave SSH password login disabled and certificate checks enabled.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/join_cluster.yml
```

Joiners run one at a time in sorted order. Both votes are needed at the two-member stage. After the third joins, two votes suffice. The [membership check](../ansible/playbooks/tasks/verify_cluster.yml) compares the cluster name, exact member list, online count and quorum on the seed and each new member.

**If a step fails**, a write may already have succeeded. Compare `pvecm status`, `pvecm nodes` and `pvesh get /cluster/status` on the affected nodes. Stop before another join. Never force a join, lower expected votes or remove cluster files to clear an error.

### Check the resulting state

```bash
uv run --locked ansible proxmox -i inventories/local/hosts.yml -m ansible.builtin.command -a "pvecm status"
uv run --locked ansible proxmox -i inventories/local/hosts.yml -m ansible.builtin.command -a "corosync-cfgtool -s"
```

Each node should see three votes, quorum of two and two connected peers on the UDP link. On each host, compare guest states, storage visibility and cluster configuration revisions with the intended configuration. Check that the shared filesystem is mounted.

```bash
findmnt --mountpoint /etc/pve
pvesh get /cluster/resources --type vm
pvesm status
sshd -T | grep -E '^(permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
```

Test fresh SSH connections from the controller and between nodes. Look for `pubkeyauthentication yes`, `permitrootlogin prohibit-password` (or its equivalent) and disabled password and keyboard-interactive logins. Preserve Proxmox-managed keys. Confirm root can still use its key before closing your console.

## Configure administrative access

1. Review existing users, realms, groups, ACLs, tokens and listening services. In **Datacenter → Permissions**, create a group for cluster administrators and assign the Administrator role at `/` with propagation for this lab's full administrators. Give a named PVE-realm user group membership. Choose narrower roles for other tasks.
2. Enroll TOTP and save recovery codes separately for human administrators, including the privileged recovery account. Test a fresh session and check effective roles before removing obsolete direct grants and disabling unused accounts. Host PAM accounts and SSH privileges are managed separately.
3. Create a dedicated API user and a privilege-separated token. Grant both `PVEAuditor` at the scope needed for inspection. Effective permissions are the intersection of the two grants. Store the one-time secret in a credential manager. For cluster-wide inspection grant this role at `/` with propagation. Review effective permissions for both identities. Provisioning permissions depend on the resources selected in Phase 4.

### Trust the API from the controller

Transfer the public CA certificate (`/etc/pve/pve-root-ca.pem` for the default CA) over verified SSH. Leave private keys on the host. Use a name or address covered by the node certificate. For a custom certificate use its issuing CA.

For the default CA, replace the example hostname with one you have verified over SSH. Compare the SHA-256 fingerprint with the certificate on a trusted node console before using it.

```bash
mkdir -p "$HOME/.config/proxmox"
scp -o StrictHostKeyChecking=yes -i ~/.ssh/proxmox-automation \
  root@node.example.org:/etc/pve/pve-root-ca.pem "$HOME/.config/proxmox/cluster-ca.pem"
openssl x509 -in "$HOME/.config/proxmox/cluster-ca.pem" -noout -fingerprint -sha256
```

Run the following in Bash. Use your own path and endpoint. The first request to the protected resource should return 401. The second should return 200 for a token with sufficient audit access. Repeat per node.

```bash
(
  set +x
  set -euo pipefail
  ca="$HOME/.config/proxmox/cluster-ca.pem"
  url="https://node.example.org:8006/api2/json/cluster/status"
  curl --disable --cacert "$ca" -sS -o /dev/null -w '%{http_code}\n' "$url"
  read -r -p 'Token ID (user@realm!name) ' id
  read -rs -p 'Token secret ' secret
  printf '\n'
  test -n "$id" && test -n "$secret" || exit 1
  printf 'Authorization: PVEAPIToken=%s=%s\n' "$id" "$secret" |
    curl --disable --cacert "$ca" --header @- -sS -o /dev/null -w '%{http_code}\n' "$url"
)
```

Fix certificate identity or trust errors before sending credentials. Check the realm and token for authentication failures and both ACLs for permission failures.

## Enable the host firewall

Use the [network policy](../architecture/network/README.md#decide-which-connections-to-allow) to check the management source, overlay peer and interface, ports, guest firewall settings and independent recovery path. Start with a disabled datacenter firewall and empty custom datacenter and node rule lists. If rules already exist, review them in place. Do not clear them to run this procedure.

1. [Stage the policy](../ansible/playbooks/configure_firewall.yml) once. The seed writes the shared inbound DROP and outbound ACCEPT policy, adds management and seed-specific exceptions and disables host enforcement. It leaves the backend unchanged.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/configure_firewall.yml
```

2. Review **Datacenter → Firewall** and each node's options and rules. On a node, use `pvesh get /cluster/firewall/rules` and `pvesh get /nodes/<node>/firewall/rules` with the intended node name. Verify administrator SSH and UI allowances, seed Tailscale management and UDP transport. Keep host switches off. Review the effect on guest filtering, then manually enable the datacenter switch under **Firewall → Options**.
3. Start with an empty host. Check `systemctl is-active proxmox-firewall` and resolve any service issue first. Before a backend change, keep that host's enforcement disabled and stop or move all its guests in an approved window. [Activate one exact hostname](../ansible/playbooks/activate_firewall.yml). This checks the staged rules, selects nftables and enables enforcement as needed.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/activate_firewall.yml --limit pve-02
```

4. Test a **new** SSH session and verified HTTPS connection, quorum, peer links and applicable overlay access. Restart only intended guests and check their connectivity. Repeat for each remaining host, leaving the busiest until last. [Verify the entire cluster](../ansible/playbooks/verify_firewall.yml) after all three are enabled.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/verify_firewall.yml
```

The verifier checks settings, service status and selected kernel rules. Inspect `nft list chain inet proxmox-firewall cluster-in` and `nft list chain inet proxmox-firewall host-in` alongside actual connection tests. If locked out, use the console or a reachable quorate node to disable enforcement on the affected host through Proxmox and review its rules. There is no automatic rollback. Avoid flushing unrelated rules or disabling filtering cluster-wide.

## Register the library

First [prepare the NAS export](../architecture/storage/README.md#create-the-library). In your ignored group variables, set a unique storage ID, the server address, absolute export path and `nfs_storage_options` to a single `vers=<supported-value>` matching your NAS. The tracked option is deliberately empty. Keep `iso` and `vztmpl` as the only content types.

The [registration play](../ansible/playbooks/configure_nfs_storage.yml) checks all members, the route and source on `vmbr0` and TCP 2049. The seed rejects an existing ID and runs `pvesm add nfs` once. If already configured, skip directly to inspection. Proxmox distributes the definition and manages mounts without per-node fstab entries.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/configure_nfs_storage.yml
```

Inspect `pvesh get /storage/example-library` on the seed. Substitute your storage ID in these checks.

```bash
uv run --locked ansible proxmox -i inventories/local/hosts.yml -m ansible.builtin.command -a "pvesm status --storage example-library"
uv run --locked ansible proxmox -i inventories/local/hosts.yml -m ansible.builtin.command -a "findmnt --mountpoint /mnt/pve/example-library"
```

Confirm all mounts are active, read/write and hard-mounted from the correct export. Check `template/iso` and `template/cache`. Only after verifying the mount, create a unique temporary directory there. Write a distinct small file as root from each node, read all three files from each node and confirm ownership maps to the restricted NAS identity. Remove only the test files and directory and check they disappeared everywhere.

If a mount fails, compare the server's supported protocol with the cluster definition and effective mount options. Check client allowlists, routes and export permissions. Inspect existing state before retrying. Correct mismatches in a maintenance window after checking for users of the mount.

Continue with [backup access](proxmox-backup-recovery.md#check-backup-jobs) and [routine operations](operations.md).
