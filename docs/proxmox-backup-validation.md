# Proxmox backup validation

Phase 3G reviewed backup security, retention, maintenance, notifications and independent configuration recovery. The [backup and recovery procedure](proxmox-backup-recovery.md) describes the design and manual procedures. Actual identifiers, precise schedules, credentials and raw operational results remain outside the public repository.

## G1: Initial audit

The audit reviewed PVE backup job configuration, PBS datastore and maintenance settings, recent tasks, available snapshots, administrative access and effective backup-token privileges.

The existing S3-backed datastore was accessible, and the task history showed successful backups and pruning for all three selected guests. The backup job ran weekly and kept only one recovery point per selected guest. Historical backup groups were also present. PBS ran daily garbage collection, had a prune job without explicit retention tiers and had no scheduled verification. The built-in administrator had no MFA, and the backup API token held DatastoreAdmin at the datastore.

## G2: Administrative security

A named PBS administrator was created with Admin at the root path. The existing privileged account was retained for recovery. User, ACL and TFA output confirmed the named account, its permissions and TOTP enrollment for both accounts. Recovery keys were confirmed by the operator. All three PVE hosts retained datastore access after MFA enrollment. Fresh login and recovery-key use were not separately captured in the retained command output.

## G3: Backup policy and permissions

The PVE job and storage defaults were changed to keep all backups, and the original recovery points remained visible. A short period of daily backups produced additional recovery points. The final policy reduces creation to twice weekly and centralizes retention in PBS.

| Setting | Outcome |
| --- | --- |
| PVE retention | Keep all; PBS owns pruning |
| PBS prune scope | Root namespace, depth 0 |
| Retention tiers | Last 2, weekly 2, monthly 1 |
| Backup frequency | Twice weekly; operator-confirmed |
| Historical backup groups | Preserved; final protection flags not separately confirmed |

The revised prune settings were observed in the job listing. The final PVE schedule was confirmed by the operator, but the revised job listing and first twice-weekly run were not supplied. The original prune preview showed the existing development VM snapshot would be retained under the earlier policy. The complete set of previews for the revised policy and the final legacy protection flags remain unverified.

The backup token identity was retained while its role was reduced from DatastoreAdmin to DatastoreBackup. Effective permissions showed only Datastore.Backup. The earlier Modify, Prune, Audit, Read and Verify privileges were no longer separately granted. Owned-backup access remains available under PBS's ownership rules.

All three PVE nodes reported active datastore access, and the existing snapshots remained visible following the change. A controlled backup was requested, but successful task output or a new snapshot after the privilege change was not supplied. The earlier successful backups do not establish that the reduced token can create new backups.

## G4: Maintenance scheduling

| Job | Observed configuration |
| --- | --- |
| Pruning | Weekly, with the revised retention tiers |
| Garbage collection | Weekly, separated from pruning by the intended cleanup interval |
| Verification | Weekly, skip recently verified snapshots, reverify after 30 days |

Garbage collection had completed successfully under the previous schedule. The new job listings confirm configuration, not successful execution under the revised schedules. The first scheduled verification and revised prune and GC results remain open. The intended verification namespace depth was zero, but the supplied listing did not expose that field. Monitor object storage requests and network usage during verification.

## G5: Notifications

The initial PVE and PBS notification configurations used the built-in Sendmail target. Native authenticated SMTP targets were configured, and the operator confirmed receipt of test messages from all three hypervisors and PBS (4 of 4). The matcher screenshots showed warning, error and unknown severity rules. The PBS screenshot showed the default matcher disabled, but the selected target assignments and default matcher state on both systems were not fully captured.

No deliberate failure was induced. Actual failed-job routing remains unverified, and complete host outages require monitoring outside the affected host.

## G6: Independent recovery

A complete VM restore and the destination capacity audit were deferred. The earlier isolated container restore onto a second host remains evidence for recovery through the existing PBS instance.

A storage audit showed that the development VM's root filesystem was close to capacity despite unallocated space within its existing LVM volume group. Most of the used space was under containerd's data directory. The root logical volume and ext4 filesystem were expanded online. The guest gained usable filesystem capacity without enlarging its virtual disk. No container or image cleanup was recorded. Physical host thin-pool headroom still needs to be checked before a restore.

The PBS configuration export initially failed because GPG could not prompt for a passphrase in the terminal. Updating the terminal environment resolved the issue. The operator confirmed successful encrypted archive creation, decryption and checksum validation, and transfer to the administrative workstation and NAS. File Station showed both the encrypted archive and checksum in the configuration share. The HBS source-selection screenshot showed the parent share selected. A successful HBS backup and restore of these specific new files, including verification of applicable filters, remains untested.

The configuration export is not a full PBS image or a copy of the S3 cache. Client-side workload encryption keys reside separately. The replacement PBS recovery procedure is documented but has not been exercised. Explicit confirmation of independent recovery credentials and backup encryption status remains open.

## Phase 3G follow-up and acceptance

| Item | Status |
| --- | --- |
| PBS administrator, ACL and TOTP enrollment | Observed; recovery keys operator-confirmed |
| PVE keep-all and reduced PBS token privileges | Observed |
| Datastore access after privilege reduction | Observed on all three hosts |
| Twice-weekly PVE schedule | Operator-confirmed; final listing absent |
| Revised prune, GC and verification schedules | Observed |
| SMTP target test delivery | Operator-confirmed, 4 of 4 |
| Notification severity rules | Observed; final target routing and actual failure delivery unverified |
| Encrypted configuration export and checksum validation | Operator-confirmed; NAS copy observed |
| New backup after token restriction and guest filesystem expansion | Pending specific task evidence |
| Legacy snapshot protection and revised prune preview | Pending explicit confirmation |
| First runs under the revised maintenance schedules | Pending |
| HBS off-site recovery of the new PBS archive | Pending |
| Independent credential inventory and snapshot encryption status | Pending explicit confirmation |
| Full VM restore, replacement PBS recovery, independent local workload backup | Deferred |

Phase 3G implemented the backup management configuration and independent exports. The remaining validation belongs in the next security review or separately authorized recovery tests. Do not destroy existing backups, broaden privileges or attach another PBS instance to the live datastore merely to repeat a test.

## Phase 3H, H5: Backup and storage validation

H5 reviewed the storage and backup configuration introduced in the preceding stages of Phase 3. The Phase 3G sections above record the results available at that time. The following checks update that record without publishing live deployment values or raw task output.

| Area | Validation result |
| --- | --- |
| Shared storage | The Proxmox storage definitions reported active across all three hosts. The shared NFSv4.1 library remained mounted and writable. |
| PBS availability | The datastore registration and dedicated local cache filesystem were checked. The cache was mounted read/write at the intended path. |
| Backup permissions | A controlled container backup succeeded under the restricted DatastoreBackup token. The resulting snapshot was present in PBS. |
| Backup policy | The PVE API confirmed the intended guest selection, twice-weekly schedule, snapshot mode, compression, destination, notification mode and keep-all retention on both the job and storage. |
| Maintenance | The first recorded scheduled verification under the revised policy completed successfully. Execution of the revised prune and garbage collection jobs remains a separate check. |
| Notifications | The PVE API confirmed the warning, error and unknown severity matcher, SMTP destination and disabled default matcher. The operator confirmed PVE and PBS notification delivery. No deliberate failure-event test was performed. |
| Backup inventory | Retired container backup groups were removed after the owner determined that their recovery points were no longer needed. The datastore inventory showed only the current workload groups. Eligible unreferenced data is left to scheduled garbage collection. |
| Verification and restoration | The operator confirmed verification of the remaining snapshots and an additional controlled guest restore. The details of the new restore were not independently recorded. The earlier isolated container restore remains separate evidence of cross-host recovery. |
| Independent configuration backup | The operator confirmed successful execution of the NAS HBS job after the encrypted PBS configuration archive and checksum were added to the configuration share. Retrieval, checksum validation and decryption of the specific off-site copy remain untested. |
| Remote administration | PBS was added to the overlay network for administration. Normal backup traffic continues over the storage network. A stale subnet route approval was removed. The intended backup-server access policy includes isolation tests; effective device identity and host access checks remain follow-up items. |

H5 operational validation is complete within the current lab scope, based on the observed results and operator confirmations. The owner deferred a live replacement-PBS recovery test. Full VM restoration and a second independent local workload backup also remain deferred. Independent recovery credential availability, snapshot encryption status, revised prune and GC execution, off-site archive recovery and final remote access validation remain follow-up checks.

Successful workload recovery through the existing PBS installation does not establish recovery after loss of PBS itself. The [backup and recovery procedure](proxmox-backup-recovery.md) describes the replacement procedure and the precautions for a separately authorized recovery exercise.
