# Back up and recover Proxmox workloads

Proxmox Backup Server (PBS) runs as a VM on the seed. The guest backups live in a Wasabi S3 datastore. Losing that host removes the backup service and its local cache together. Keep the information needed to reconnect to the datastore somewhere else.

```mermaid
flowchart TB
    pve["Selected VMs and containers"] --> pbs["PBS VM"]
    pbs -->|Backup data| s3["S3 datastore"]
    pbs --- cache["Local cache disk"]
    pbs -->|Encrypted export| pc["Admin workstation"]
    pc -->|Archive and checksum| nas["NAS configuration share"]
    nas -->|HBS backup| cfg["Separate off-site destination"]
```

The cache speeds up access. It cannot serve as an independent backup. The NAS library holds installation media. Its separate configuration share holds recovery files.

## Set up the backup service

1. Create a PBS VM on local storage, with its NIC on [Storage](../architecture/network/README.md). Give it an OS disk and a separate cache disk. Install PBS and configure time, name resolution and updates. Use `lsblk -f` to identify the cache disk by size and stable identity. Format only a confirmed empty disk. Create a dedicated mount point, add the filesystem UUID and type to `/etc/fstab` and mount it. Confirm `findmnt --mountpoint /mnt/datastore/example-cache` shows the dedicated disk after a restart. Substitute your own mount path.
2. Create a named PBS administrator with the Admin role at `/`. Retain a recovery login and console access. Enroll both human accounts in MFA, store recovery codes separately and test a fresh login. Restrict any Tailscale administration to approved devices.
3. In **Configuration → S3 Endpoints**, add an endpoint with the intended region and protected credentials. For a **new** datastore, select the dedicated bucket, endpoint and local cache path. Record the datastore name and object prefix securely. For existing backup data use [the recovery procedure](#recover-pbs-after-host-loss).
4. Create a dedicated backup identity and API token. Give the user and token the required `DatastoreBackup` access at `/datastore/example-store` with propagation. Check effective privileges and group ownership. Preserve the owner identity when reducing privileges. Keep administrative operations in PBS.
5. In PVE, select **Datacenter → Storage → Add → Proxmox Backup Server**. Use the storage LAN endpoint, verified TLS trust, token ID and secret, PBS datastore and an ID such as `example-backup`. Use that same ID for `maintenance_pbs_storage_id` in your [local inventory](../ansible/README.md#set-up-the-controller). Check access from each member after joining.
6. In **Datacenter → Backup**, select application guests and exclude PBS itself. Set the storage and job retention to `keep-all=1` so PBS controls pruning. Back up a selected guest, verify its snapshot and [restore it in isolation](#restore-a-guest) before relying on the schedule. Configure [notifications](operations.md#route-native-alerts) for both systems.

## Backup policy

Choose the schedule by asking how much work you can afford to lose. Spacing two successful weekly jobs three and four days apart leaves up to four days of work at risk. A missed job extends that window. Take an additional recovery point before a risky change and use application-aware backups where needed.

| Job | Example policy | What it does |
| --- | --- | --- |
| PVE backup | Twice weekly, spaced apart, snapshot mode and Zstandard | Captures selected guests. Check included disks, mount points and any excluded data. |
| PBS prune | Weekly in the root namespace, maximum depth 0. Keep last 2, weekly 2 and monthly 1. | Applies rules per group. Preview the survivors and account for protected snapshots and other namespaces. |
| PBS garbage collection | Weekly after pruning | Reclaims unreferenced chunks after the grace period. Never delete chunks in the bucket or cache manually. |
| PBS verification | Weekly, skip recently verified snapshots and reverify after 30 days | Checks stored data. A restore checks whether a guest actually works. |
| NAS HBS | Daily to a separate destination | Protects configuration exports. Only new exports capture new PBS settings. |

Space these jobs apart. Deduplication and compression affect usage. Check object-storage consumption, requests, retrieval costs and minimum storage periods separately from local cache capacity. Snapshot protection and a scoped token alone do not establish immutability.

## Check backup jobs

Names below are illustrative. `example-backup` is the PVE storage ID. `example-store` is the PBS datastore behind it. On PVE review the job, destination and actual recovery points.

```bash
pvesh get /cluster/backup --output-format json-pretty
pvesh get /storage/example-backup --output-format json-pretty
pvesm list example-backup --content backup
```

From the controller in `ansible/`, confirm the storage is active on every cluster member.

```bash
uv run --locked ansible proxmox -i inventories/local/hosts.yml -m ansible.builtin.command -a "pvesm status --storage example-backup"
```

On PBS compare the configured jobs with task results, verification status, ACLs and the latest snapshot for each guest. Investigate missing or unexpectedly old backups even when a schedule is enabled.

```bash
proxmox-backup-manager datastore show example-store --output-format json-pretty
proxmox-backup-manager prune-job list
proxmox-backup-manager garbage-collection list
proxmox-backup-manager verify-job list
proxmox-backup-manager task list --all true --limit 20
proxmox-backup-manager acl list
proxmox-backup-manager user permissions 'backup@pbs!example-token' --path /datastore/example-store
```

## Independent configuration backup

After significant changes, export the PBS configuration while settings are stable. This includes authentication files, private key material, datastore settings, jobs and ACLs, plus networking and mount references. It excludes the OS image, Linux account database, cache and PVE-side encryption keys. Treat even the encrypted archive as sensitive.

On an interactive PBS root terminal with Bash, tar and GnuPG, use a unique passphrase stored separately. The following streams directly into GPG, checks decryption and writes a checksum only after the archive can be read.

```bash
(
  set -euo pipefail
  umask 077
  GPG_TTY="$(tty)"
  export GPG_TTY
  gpg-connect-agent updatestartuptty /bye
  cd /root
  archive="pbs-config-$(date +%Y%m%d-%H%M%S).tar.gz.gpg"
  test ! -e "$archive"
  tar --acls --xattrs -C / -czf - \
    etc/proxmox-backup etc/network etc/hostname etc/hosts etc/fstab |
    gpg --symmetric --cipher-algo AES256 --no-symkey-cache --output "$archive"
  gpg --no-symkey-cache --decrypt "$archive" | tar -tzf - >/dev/null
  sha256sum "$archive" > "$archive.sha256"
  printf 'Verified %s and created its checksum\n' "$archive"
)
```

A failed pipeline may leave an incomplete file. Use only a successfully verified archive. Transfer it and its checksum over an authorized channel to a protected directory on the administrative workstation and the [NAS configuration share](../architecture/storage/README.md#protect-configuration-files). Keep several versions outside Git.

Confirm the HBS job includes that directory and review exclusion filters. Restore the newest pair into a different directory. Run the following on the independent copies, substituting the actual filename. Compare the checksum with a trusted copy, since anyone able to replace both files can also replace the checksum.

```bash
(
  set -euo pipefail
  archive="pbs-config-REPLACE_ME.tar.gz.gpg"
  sha256sum -c "$archive.sha256"
  gpg --no-symkey-cache --decrypt "$archive" | tar -tzf - >/dev/null
)
```

### Recovery credentials

Keep the export passphrase, S3 details and credentials, PBS token secret, administrative and MFA recovery credentials, SMTP, NAS and HBS credentials, and any client-side backup keys and passwords accessible independently of the lab. Configuration files can contain hashes in place of usable passwords.

On PVE, `test -s /etc/pve/priv/storage/example-backup.enc` checks for a current key without printing it. Check encryption per snapshot. Older backups can require different keys even if today's file is absent.

## Restore a guest

1. Choose a verified snapshot. Review its manifest, disks, memory, CPU requirements, attached devices, excluded paths and required encryption keys. Check destination free space and thin-pool data and metadata.
2. In the destination node's backup storage, select the snapshot and **Restore**. Use a new, unused ID and approved destination storage. Leave automatic start and live restore off. Generate unique MAC addresses where supported.
3. Before boot, disconnect every guest network interface and remove or isolate device mappings, tunnels and shared writable paths. A new MAC leaves duplicate hostnames, overlay identities and application credentials intact.
4. Boot from the console. Check login, filesystems, data freshness, service definitions and application behavior. Keep automation and external integrations isolated. Confirm the original guest remains healthy. For a drill, remove only the temporary guest after checking its ID. For recovery, resolve identity conflicts and isolate the original before reconnecting.

## Recover PBS after host loss

**Only one PBS instance may use the S3 datastore at a time.** Isolate the old server and its jobs first. Use a separate dataset for practice. An isolated container restore on another host exercised the guest recovery path. Use the following procedure when the backup service itself is lost.

1. Retrieve and verify the configuration archive, checksum and independent credentials. Inspect the files in protected storage. Avoid replacing a running installation's configuration wholesale.
2. Install a compatible PBS release on surviving hardware. Recreate the network and persistent cache mount for the new machine. Verify capacity and ownership before attaching storage.
3. Follow the installed release's [existing S3 datastore reuse procedure](https://pbs.proxmox.com/docs/storage.html). Preserve endpoint, region, bucket, original datastore name and prefix. Keep maintenance jobs disabled while reviewing the recovered data.
4. Restore or recreate accounts, MFA, ACLs, token access and certificate trust with correct ownership and permissions. Check group ownership. Verify the replacement server's certificate or fingerprint independently before updating trust in PVE.
5. Confirm existing snapshots are visible and their keys are available. Restore an isolated guest before reconnecting workloads. Re-enable schedules and notifications deliberately, then check new backup, verification, pruning and garbage collection results.
