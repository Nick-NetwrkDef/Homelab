# Operate the lab

Use these procedures after [cluster setup](proxmox-setup.md) and [backup configuration](proxmox-backup-recovery.md). Run Ansible from `ansible/` with a reviewed local inventory. Substitute your own names, device paths and storage IDs. PBS runs in a VM and has a separate operating system, so check it directly.

## Check the cluster

Run the [read-only checks](../ansible/README.md#check-the-running-cluster) before maintenance and after each host returns. The [health playbook](../ansible/playbooks/verify_health.yml) expects all three hosts in normal execution. These thresholds describe the playbook's decisions.

| Check | Expected result | If it fails |
| --- | --- | --- |
| Membership and transport | Correct cluster, three online nodes, quorum, one UDP link and two connected peers per host | Compare `pvecm status` and `corosync-cfgtool -s` on each reachable node. Check VLANs and physical links. |
| Time and services | NTP synchronized, normal Chrony leap state, correction at most 100 ms, no failed units and required services running | Check `chronyc tracking`, `chronyc sources -v` and `systemctl --failed`. Inspect service logs and dependencies. |
| Storage | Each required local, shared and PBS backend enabled and active, with positive capacity and usage below 90% | Compare `pvesm status`, `findmnt` and actual mount sources. Check PBS and object storage separately. |
| Local capacity | Root and thin data below 90%, thin metadata below 85% | Compare `df -h /` and `lvs -o vg_name,lv_name,data_percent,metadata_percent`. Check both thin-pool values before allocating disks. |
| NVMe | SMART passed, zero critical warnings and media errors, spare above threshold and endurance used below 95% | Inspect `smartctl -H -A -d nvme /dev/nvme0` and `smartctl -l error -d nvme /dev/nvme0` on the correct device. |

The play checks running services, including Corosync, the PVE daemons, firewall, journal, Chrony, SMART, SSH and configured extras. A unit can be started by another unit even if its own enable flag is off. Check `systemctl list-dependencies --reverse corosync.service` before changing startup behavior.

NVMe temperature and cumulative error-log entries are reported separately. A rejected command can increment the log without a media error. Compare the new entries, kernel messages and changes over time. If an assertion conflicts with the source command, inspect its output format before changing a threshold.

## Check PBS

Run on PBS. Replace the sample mount path everywhere. Confirm the cache is on the expected separate disk so a missing mount cannot silently consume root space.

```bash
systemctl --failed --no-pager
systemctl is-active proxmox-backup.service proxmox-backup-proxy.service systemd-journald.service tailscaled.service
timedatectl
findmnt --mountpoint /mnt/datastore/example-cache
df -hT / /mnt/datastore/example-cache
proxmox-backup-manager datastore list
journalctl -u proxmox-backup -u proxmox-backup-proxy --since "24 hours ago" -p warning --no-pager
```

Confirm the services are active, time is synchronized, the filesystem is writable and the datastore points to the mounted path. Investigate unexpected authentication events. Check [snapshot and verification results](proxmox-backup-recovery.md#check-backup-jobs) separately. A registered datastore alone cannot tell you whether the latest backup succeeded.

## Configure local journals

The [drop-in](../ansible/files/90-homelab-retention.conf) enables persistent, compressed journals with a 2 GiB size limit, a 10 GiB free-space target and a 90-day age limit. Space pressure can shorten history. Preserve any records you still need before tightening limits.

Check `systemctl is-active systemd-journald`, `ls -ld /var/log/journal` and `df -h /var/log/journal` first. The [logging play](../ansible/playbooks/configure_logging.yml) expects the directory to exist. Preview on one node.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/configure_logging.yml --limit pve-02 --check --diff
```

The diff predicts file changes. The configuration report still shows the running host's files. After review, apply to the same host.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/configure_logging.yml --limit pve-02
```

The play backs up a replaced file and restarts journald only when the drop-in changes. Check the node using the commands below. If healthy, rerun without the limit to process hosts one at a time. A subsequent full run should show zero changes.

On PBS, compare the same file with `/etc/systemd/journald.conf.d/90-homelab-retention.conf`. Back up any existing file before replacement. Create the directory as root with mode 0755 if needed, install the reviewed file as root with mode 0644 and run `systemctl restart systemd-journald` only on change. For example, after transferring the reviewed file to `/root` on PBS and confirming a change is needed, run the following on PBS.

```bash
(
  set -eu
  install -d -m 0755 /etc/systemd/journald.conf.d
  install -o root -g root -m 0644 /root/90-homelab-retention.conf \
    /etc/systemd/journald.conf.d/90-homelab-retention.conf
  systemctl restart systemd-journald.service
)
```

On the changed system, inspect the effective policy and journal history.

```bash
systemctl is-active systemd-journald
systemd-analyze cat-config systemd/journald.conf
journalctl -u systemd-journald -n 10 --no-pager
journalctl --disk-usage
journalctl --list-boots --no-pager
```

Look for the intended settings, any later overrides, a persistent system journal and its active limit. To test persistence directly, write a harmless marker and read it back from disk. This adds one log entry.

```bash
logger -t journal-test "Checking persistent storage"
journalctl --sync
journalctl --directory="/var/log/journal/$(cat /etc/machine-id)" -t journal-test -b -n 1 --no-pager
```

## Route native alerts

1. Configure an authenticated SMTP target under **Datacenter → Notifications** in PVE and **Configuration → Notifications** in PBS. Use separate credentials and encrypted transport, such as STARTTLS on TCP 587 where supported. PVE shares the configuration across nodes. PBS maintains its own.
2. Create an enabled matcher for warning, error and unknown severities and select the intended target. Review each job's notification mode. Test from each node and PBS and confirm receipt before disabling redundant default matchers.
3. Check `journalctl -u smartmontools -b` against the physical drives and inspect `/etc/smartd.conf`. Follow local root mail through the notification system. A successful SMTP test covers the destination only. Check matcher handling of actual events separately. A powered-off host cannot send its own alert.

For an authorized delivery test on a host with a sendmail-compatible interface, send a labeled message to local root and check its arrival at the intended destination. This exercises the local mail path independently of the SMTP target test.

```bash
printf 'To: root\nSubject: [TEST] Local mail delivery\n\nChecking system mail routing.\n' | /usr/sbin/sendmail -t
```

For NAS and network incidents, start with the [native troubleshooting sources](../architecture/observability/README.md).

## Update Proxmox VE

### Review the proposed changes

Verify current backups, console access, all three votes, storage and guest state. Reserve a window without competing jobs. [Audit](../ansible/playbooks/audit_packages.yml) reports repository policy, versions, capacity and storage. It checks package integrity, failed services and cluster state. Inspect the storage report yourself.

[Planning](../ansible/playbooks/plan_updates.yml) includes the audit. It **refreshes APT indexes** on all nodes, then simulates the upgrade. It rejects held packages, removals and unexpected summaries.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/plan_updates.yml
```

Review package sources, warnings, kept-back packages, kernel changes and available space. Resolve storage or package failures before continuing. Never skip failed prerequisites or override the target.

### Work on one host at a time

1. Start with an empty node. Keep the other two online to retain quorum. Use `qm list` and `pct list` to record running and intentionally stopped guests. Check autostart settings and any local device dependencies before rebooting or relocating a guest. Stop or safely move workloads so **all local guests are stopped or absent**. Prevent concurrent guest starts and package changes.
2. Check PBS before stopping its VM. [Installation](../ansible/playbooks/apply_updates.yml) omits the PBS storage check only on `maintenance_pbs_host` to allow that planned outage. Verify the host assignment yourself. The library and local storage must remain active.
3. Select one exact inventory name. Installation refreshes indexes and simulates again.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/apply_updates.yml --limit pve-02
```

4. Review this latest transaction. Recheck guest state immediately before entering `UPDATE pve-02`, substituting the chosen hostname. After approval the play checks quorum and reads the guest list again, but does not enforce the second result or repeat the simulation. If anything changes, stop and reassess.
5. The play uses `--no-remove` and keeps existing configuration on dpkg conflicts. Review warnings and any new configuration files. It checks packages, services and firewall rules. Guest changes and reboots remain manual.

On the target, inspect the installed packages and running kernel.

```bash
pveversion -v
uname -r
dpkg --audit
apt-get -s dist-upgrade
```

A missing reboot marker cannot rule out a kernel change. Reboot if needed, verify the running kernel, restore the intended guests and confirm PBS access. Run the [full checks](../ansible/README.md#check-the-running-cluster) and test workload connectivity before touching another host. On failure inspect actual state first. Packages may already have changed.

## Update PBS separately

Choose a window with no backup, prune, garbage collection or verification tasks. Have a recent [independent configuration backup](proxmox-backup-recovery.md#independent-configuration-backup) and console access. Run the PBS checks above, then inspect sources, holds, space and the simulated transaction inside PBS.

```bash
proxmox-backup-manager versions
proxmox-backup-manager task list
apt-cache policy
apt-mark showhold
dpkg --audit
apt-get -o APT::Update::Error-Mode=any update
apt-get -s dist-upgrade
```

Resolve errors and review removals or unexpected changes before proceeding. If approved, run `apt-get --no-remove dist-upgrade` interactively. Review configuration prompts and `dpkg --audit`. After any controlled reboot compare `proxmox-backup-manager versions` and `uname -r` with the intended versions. Repeat the [PBS checks](#check-pbs), confirm storage access from each PVE node and review the next backup result.
