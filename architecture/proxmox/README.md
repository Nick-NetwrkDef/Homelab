# Proxmox VE

I kept the existing desktop as the first cluster member, or **seed**, because it already held guest definitions and storage settings. Joining a cluster replaces local Proxmox configuration. The two smaller machines joined empty. After formation all three members have the same voting power.

## Prepare the hosts

1. Enable hardware virtualization. Install Proxmox VE on local SSDs on the new machines. Preserve the existing host and back up its guests. Give each node a unique short hostname and a stable management address. Check that every name resolves to the correct management address on every node.
2. Configure the [VLAN-aware bridge and transport interface](../network/README.md#configure-the-networks). Keep a console available while changing networking.
3. Enable the Debian repositories for the installed release, including security updates, and the matching PVE channel. This lab uses no-subscription with enterprise and test channels disabled. Install the appropriate CPU microcode, align the PVE builds and running kernels, and check Chrony on every host.
4. On each host, inspect the following before [setting up Ansible](../../ansible/README.md). Resolve failed units, unsynchronized clocks, disk warnings or missing storage before [forming the cluster](../../docs/proxmox-setup.md).

```bash
hostname -s
pveversion -v
uname -r
chronyc tracking
systemctl --failed
pvesm status
lvs -o vg_name,lv_name,lv_size,data_percent,metadata_percent
smartctl --scan
```

Use the detected device with `smartctl -H -A`. Check available memory and both LVM-thin percentages on the **destination host** before placing a guest. Thin pools allocate space as data is written. Either data or metadata exhaustion can interrupt guest writes.

## Place the guests

| Decision | Reason |
| --- | --- |
| Run development systems and Proxmox Backup Server (PBS) in VMs | Each gets its own kernel. Keep application packages and container networking off the hypervisor. |
| Use unprivileged LXC for compatible Linux services | It saves memory by sharing the host kernel. Use a VM where stronger isolation or a separate kernel matters. |
| Keep guest disks on `local-lvm` | Each node owns a separate pool. Identical names let the same configuration work on different machines. |
| Use `local` for host files and the [NAS](../storage/README.md) for shared media | Local archives consume root space. The shared library holds ISOs and templates. |
| Leave headroom on the smaller nodes | A restore needs enough local space and RAM. With mixed CPU vendors, plan for a cold move or restore and verify CPU compatibility. |

Tag each guest NIC for its role. The PBS VM uses Storage and development guests use Services. A future K3s cluster will manage pods inside VMs and have its own etcd quorum.

## What happens if a host stops?

Corosync tracks membership. The cluster filesystem (pmxcfs) shares Proxmox settings under `/etc/pve`, including roles, guest definitions and storage configuration. Linux accounts, SSH configuration, interfaces, package updates and guest disks stay local.

With one vote per host, **two votes keep configuration writable**. With only one member reachable, cluster configuration becomes read-only. A guest on a surviving host can keep running. There is no automatic guest failover. Restore connectivity and check `pvecm status` before making changes.

If the desktop fails, the two remaining members can still have quorum while the PBS VM and its cache are unavailable. [Recover PBS first](../../docs/proxmox-backup-recovery.md#recover-pbs-after-host-loss), then restore the guests. This is why the PBS configuration and keys need independent copies.

[Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html) · [Routine operations](../../docs/operations.md)
