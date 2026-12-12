# Proxmox backup and recovery procedure

PBS runs in a VM on the desktop and stores completed workload backups in Wasabi through an S3-backed datastore. A separate local cache disk reduces object storage requests. The QNAP NFS library contains installation media and templates rather than workload backups. An independently encrypted configuration export, copied to the workstation and the NAS configuration share, provides a starting point for rebuilding PBS.

This procedure records the design implemented during Phase 3G and the operational results of the Phase 3H H5 review. Actual endpoint addresses, account names, storage identifiers, job identifiers and precise schedules remain in the operator's private configuration. The [backup validation record](proxmox-backup-validation.md) distinguishes completed checks from deferred recovery exercises. Any live changes or restore operations require separate authorization.

## Backup policy

| Setting | Design |
| --- | --- |
| Backend | PBS S3 datastore backed by Wasabi |
| Local cache | Dedicated virtual disk; its size does not measure object storage consumption |
| Guest selection | Selected development and application VMs and LXCs; exclude PBS itself |
| Mode | Snapshot |
| Compression | Zstandard |
| PVE job and storage retention | `keep-all=1` |
| PBS prune scope | Root namespace, max-depth 0 |
| PBS retention | Keep last 2, weekly 2, monthly 1 |
| Verification | Skip recently verified snapshots and reverify after 30 days |

| Operation | Frequency |
| --- | --- |
| Guest backup | Twice weekly, spaced across the week |
| Pruning | Weekly |
| Garbage collection | Weekly, after pruning with time for the chunk cleanup grace period |
| Verification | Weekly |
| HBS configuration backup | Daily |

The present development workloads do not need daily full-guest recovery points. With the selected twice-weekly spacing, the maximum scheduled gap is four days if all jobs succeed. Version-controlled code is only part of the recovery requirement; local configuration, application state and uncommitted changes still need protection. Manual backups before significant changes can provide additional recovery points.

PBS compresses and deduplicates backup data. Snapshot logical sizes do not represent actual S3 usage, and repeated backups do not necessarily consume the full logical disk capacity each time. Review actual storage consumption, request activity and minimum storage-duration charges separately.

Retention is evaluated per backup group rather than by removing all backups older than a fixed date. Protected snapshots are retained separately. Pruning removes recovery points, while garbage collection later reclaims eligible unreferenced chunks. Preview retention changes before applying them. During H5, the retired container backup groups were removed after confirming that their recovery points were no longer needed. Leave eligible unreferenced chunks to scheduled garbage collection rather than deleting objects or cache files directly. Snapshot protection and restricted backup-token privileges do not establish immutable storage.

## Administrative access and notifications

PBS has a named administrator with the Admin role at the root path and a built-in privileged account for recovery. Both have TOTP enrolled and operator-confirmed recovery keys. Keep local console access and administrative recovery credentials independently available.

The PVE backup token uses DatastoreBackup at the intended datastore with propagation. Its identity is preserved so it can access its owned backup groups. Retention is handled independently by PBS. When reducing permissions or recovering the datastore, verify effective privileges and backup-group ownership. Do not grant broader administration simply to resolve a failed operation without first diagnosing the failure.

PVE and PBS use separate native SMTP configurations. Gmail supports authenticated SMTP through `smtp.gmail.com` on port 587 with STARTTLS; use an appropriate app password rather than the primary account password. Separate app passwords for the PVE cluster and PBS allow independent revocation. Keep the actual sender, recipients and credentials outside the repository.

A notification matcher selects warning, error and unknown severities, directs them to the SMTP target and excludes routine success notifications. During H5, the PVE matcher and destination were confirmed through the API, and the operator confirmed notification delivery from PVE and PBS. Verify target assignments after changes and disable redundant default matchers only after confirming delivery. PVE shares notification configuration across its cluster, while PBS requires its own configuration. Test delivery from each hypervisor and PBS. Successful target testing does not prove actual failure-event routing or detect a host that cannot send notifications.

PBS is also connected to Tailscale for remote administration. Normal workload backup traffic remains on the storage network. The intended overlay policy uses a separate backup-server identity and denies workload-initiated connections to PBS. Verify the actual device identity, access policy and destination firewall before relying on that isolation. Overlay access does not replace PBS authentication or provide independent access if the underlying hypervisor is unavailable.

## Read-only operational checks

The following commands use illustrative identifiers, consistent with the architecture's example PVE storage ID. Replace them with the intended local deployment values. Do not run remote tasks against the tracked example inventory. Keep output containing deployment details private.

On a PVE host:

```bash
pvesh get /cluster/backup --output-format json-pretty
pvesh get /storage/pbs-backup --output-format json-pretty
pvesm list pbs-backup --content backup
```

From the Ansible controller in `ansible/`, using an authorized local inventory:

```bash
uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command \
  -a "pvesm status --storage pbs-backup"
```

On PBS (the datastore and token suffix below are examples):

```bash
proxmox-backup-manager datastore show example-store --output-format json-pretty
proxmox-backup-manager prune-job list
proxmox-backup-manager garbage-collection list
proxmox-backup-manager verify-job list
proxmox-backup-manager task list --all true --limit 20
proxmox-backup-manager acl list
proxmox-backup-manager user permissions 'root@pam!example-token' --path /datastore/example-store
```

Check actual task results, backup inventories and verification status rather than relying on scheduled settings alone. Monitor local cache capacity and object storage activity during verification. An S3-backed verification job can generate substantial downloads and requests.

## Independent configuration backup

The configuration export captures `/etc/proxmox-backup/`, including datastore and S3 settings, authentication files, access control, maintenance jobs, notifications and private key material. It also includes standard network, hostname, hosts and filesystem configuration files for reference during reconstruction. It is not a full operating system image and does not include the local cache, Linux account database or PVE-side backup encryption keys.

Create an updated export manually after significant configuration changes, while no administrator is modifying the configuration. Confirm tar and GPG are installed. On an interactive PBS root terminal, confirm that a terminal device is available and refresh the GPG agent's terminal environment:

```bash
tty
export GPG_TTY="$(tty)"
gpg-connect-agent updatestartuptty /bye
```

Use a unique archive passphrase kept in an independent credential store. The following procedure streams the archive directly into GPG without creating a plaintext intermediate file:

```bash
(
  set -euo pipefail
  umask 077

  BACKUP="/root/pbs-config-$(date +%Y%m%d-%H%M%S).tar.gz.gpg"

  tar --acls --xattrs -C / -czf - \
    etc/proxmox-backup \
    etc/network \
    etc/hostname \
    etc/hosts \
    etc/fstab \
    | gpg --symmetric --cipher-algo AES256 \
      --no-symkey-cache \
      --output "$BACKUP"

  echo "Created: $BACKUP"
  sha256sum "$BACKUP"
)
```

If the encryption fails because the agent cannot prompt for a passphrase, verify that the session has a terminal and refresh GPG_TTY. An unsuccessful attempt can leave an incomplete file. Use only the archive produced by a successful command. Do not pass the encryption passphrase as a command-line argument or put it in a script.

Set BACKUP to the successful archive filename, then validate decryption and tar readability without extracting the archive. Create a checksum for transfer validation:

```bash
BACKUP="/root/pbs-config-REPLACE_ME.tar.gz.gpg"
(
  set -euo pipefail
  gpg --no-symkey-cache --decrypt "$BACKUP" | tar -tzf -
  echo "Archive validation successful"
)
(
  set -euo pipefail
  umask 077
  cd /root
  NAME="$(basename "$BACKUP")"
  sha256sum "$NAME" > "$NAME.sha256"
)
```

Transfer the archive and checksum over an existing authorized path to a protected directory on the administrative workstation. Do not relax SSH or firewall policy merely to copy these files. From the destination directory, substitute the transferred checksum filename and verify it:

```bash
sha256sum -c pbs-config-REPLACE_ME.tar.gz.gpg.sha256
```

Upload both files to a dedicated subdirectory of the NAS configuration backup share. The existing HBS job selects the parent share and sends encrypted configuration backups to a separate object storage destination. Confirm source coverage and exclusion filters. After a successful backup, restore the new files into a separate temporary directory using HBS and repeat checksum and decryption checks without overwriting the source.

Keep several validated versions outside Git. Automated exports and archive retention have not been configured. The workstation and NAS copies were established. The operator confirmed successful execution of the HBS job during H5 after the archive was added. Recovery of the specific off-site archive and checksum, including independent decryption, remains untested.

## Recovery credentials

Keep the archive passphrase, S3 endpoint and region, access credentials, PBS API token secret, administrative credentials and MFA recovery keys, SMTP app passwords, NAS and HBS recovery credentials and any client-side workload encryption keys independently accessible. Authentication files may contain hashes instead of recoverable plaintext credentials.

The following read-only check uses the illustrative PVE storage ID to look for a current client-side backup encryption key without displaying its contents:

```bash
if test -s /etc/pve/priv/storage/pbs-backup.enc; then
    echo "Backup encryption key exists"
else
    echo "No current backup encryption key found"
fi
```

Inspect snapshot encryption status and confirm that the original keys and passwords are recoverable before attempting a restore. An absent current key does not establish that older backups were unencrypted. The credential inventory and actual encryption status remain separate validation items.

## Replacement PBS recovery

This is a planned runbook rather than a tested cutover. A live replacement-PBS exercise was deferred during H5. Consult the [PBS storage documentation](https://pbs.proxmox.com/docs/storage.html) for the installed version's supported S3 datastore reuse procedure.

1. Confirm that the original PBS instance is permanently offline or isolated from the existing datastore, including scheduled jobs. Only one PBS instance may operate on the same S3 datastore at a time.
2. Retrieve the encrypted configuration archive, checksum and independent credential inventory. Validate the archive and inspect it in a protected scratch location.
3. Install a compatible PBS version on surviving infrastructure. Check local cache capacity, RAM, network access and filesystem configuration. Recreate the cache mount; do not blindly restore the old fstab or network files.
4. Recover the S3 endpoint and bucket settings. Use the supported existing-datastore reuse procedure, preserving the original datastore name and prefix. Avoid creating a new unrelated datastore or overwriting existing objects. Keep maintenance jobs disabled until the recovered configuration has been reviewed.
5. Recover or recreate administrative identities, token authentication, ACLs and MFA settings. If restoring authentication and TLS files, follow the compatible version's configuration restoration procedure and preserve permissions and ownership. Account for backup-group ownership if the token is replaced. Do not blindly overlay the archive on a running PBS instance.
6. Re-establish PVE access with verified certificate trust and appropriate authentication. Confirm the existing recovery points and required encryption keys before restoring workloads. Do not bypass TLS verification.
7. Restore an isolated test guest. Confirm the operating system boots, files and services are present, and duplicate guest identities are resolved before network access is restored.
8. Reinstate the intended backup and maintenance schedules and test notifications. Check new backup, prune, GC and verification task results.

Do not connect a second PBS instance to the live S3 datastore for a test. Exercise recovery through a separately authorized cutover or an isolated dataset.

## Workload restoration

An isolated container restore to another physical host succeeded during infrastructure preparation. During H5, the operator confirmed verification of the remaining snapshots and an additional controlled guest restore. Details of the later restore were not independently recorded. A complete VM restore remains deferred. Before testing one, inspect the backup manifest, virtual disk sizes, memory requirements and any hardware dependencies. Compare them with the intended destination's available storage and thin-pool data and metadata headroom.

The development VM's root logical volume was expanded online within its existing virtual disk during Phase 3G. The operation did not increase the provisioned virtual disk capacity. A backup taken before the expansion retains the earlier filesystem layout. Later backups of the development VM were present in the H5 inventory, but the restored filesystem layout and backup contents have not been independently checked.

For a test restore, select a snapshot, restore to a new unused guest ID on approved destination storage, generate unique MAC addresses and leave automatic start and live restore disabled. Disconnect the cloned VM's network interfaces before boot. A new MAC address alone does not prevent collisions involving hostnames, overlay network identities, SSH keys or application state. Use the console to check boot, authentication, files and services. Confirm the original guest is unaffected before removing only the test guest.

There is no independent local workload backup yet. A second NAS is a possible future destination, subject to evaluating storage compatibility, capacity, retention and isolation. The PBS cache is not an additional backup copy.
