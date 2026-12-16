# Infrastructure observability validation

Phase 3H H7 reviewed the native infrastructure monitoring and logging features, standardized journal retention and implemented repeatable health verification. This record describes the validation performed in the homelab without publishing deployment identifiers, raw configuration exports, host-specific measurements or operational logs.

## H7.1: Existing visibility

| Component | Reviewed |
| --- | --- |
| Proxmox VE | Native resource metrics, task history, journal retention, SMART daemon and metric-server settings |
| PBS | System journal, backup service health, datastore and task history |
| NAS | QuLog storage and retention, disk/RAID health and backup-job visibility |
| UniFi | Availability of native device, traffic and security monitoring features |

The Proxmox and PBS hosts retained local journals across reboots. The vendor journal forwarding setting was present; that setting alone does not establish external delivery. The SMART daemon registered a physical NVMe device on each hypervisor. Additional NAS and UniFi logging and alert configuration details were not fully verified.

See the [observability architecture](../architecture/observability/README.md) for how these sources fit together.

## H7.2: Persistent system journals

The [logging playbook](../ansible/playbooks/configure_logging.yml) installs a reusable systemd journal retention drop-in. The [example policy](../ansible/files/90-homelab-retention.conf) enables persistent storage and compression, limits journal usage to 2 GiB, requests 10 GiB of remaining filesystem space and sets a maximum retention age of 90 days. Review these settings for the available capacity and operational requirements before use. The limits can prune older records sooner; they do not guarantee a minimum retention interval.

The initial check-mode pilot previewed the intended filesystem changes. The initial live rollout included a redundant restart on the pilot node; the committed playbook uses a handler and serial execution. The policy was applied and read back on all three hypervisors, with journald active and the new maximum reported by its startup logs. A subsequent full run completed without changes or failures. PBS received the equivalent configuration manually; a tagged test event was read back from its persistent journal and historical boot records remained available.

The supplied results did not establish an explicit independent test-message readback on every PVE node. Kernel audit collection was not changed. Native task histories, NAS records and UniFi logs are not subject to this journal policy.

## H7.3: Infrastructure health

| Check | Result in the homelab |
| --- | --- |
| Expected cluster membership and quorum | Passed on all members |
| Corosync connectivity | Both remote peers connected from each node |
| NTP and Chrony | Synchronized; normal leap status and clock corrections within the selected threshold |
| Required systemd services | Loaded, active and running; no failed units |
| Proxmox storage | Required local, shared library and PBS storage reported enabled and active |
| Root filesystem and LVM | Within the selected capacity thresholds |
| NVMe SMART health | Passing health assessments, no critical warnings or media/data-integrity errors, adequate spare and endurance remaining |

Systemd runtime state is checked rather than requiring a particular enablement state for every unit; a service can be started by a dependency. Shared storage capacity represents the same underlying storage across members and must not be summed as if each node had independent capacity.

An NVMe's historical command error-log count is not equivalent to a media failure. The health check reports temperature and cumulative error-log entries without asserting that the latter is zero. Critical warnings, media errors, spare capacity and endurance are evaluated separately. Trends and device-specific temperature limits still require review.

### Automated verification

The [health verification playbook](../ansible/playbooks/verify_health.yml) reuses the existing cluster verification task and collects read-only data for all three members. An initial Corosync parsing assertion failed despite successful probe collection. After correcting the parsing, the complete cluster passed with no changes, failures or unreachable nodes.

The reusable playbook evaluates the following operational thresholds:

| Metric | Example threshold |
| --- | --- |
| Remaining clock correction | At most 100 ms |
| Reported storage use, root filesystem use and thin-pool data use | Below 90% |
| Thin-pool metadata use | Below 85% |
| NVMe endurance consumed | Below 95% |

These thresholds are operational review criteria, not universal hardware failure specifications. The published version replaces live storage and device dependencies with the ignored local inventory's variables. The original version was exercised in the homelab; the sanitized configuration needs its own local review and validation. Negative tests for every final assertion were not recorded. A successful run is a point-in-time assessment and does not validate every workload or recovery path.

### PBS manual verification

PBS is a separate VM and not a member of the PVE inventory. Its manual checks found no failed systemd units, active backup API, backup proxy, journald and remote-access services, and synchronized time. The operating system and cache filesystems had available capacity, the cache was mounted read/write on its intended filesystem, and the datastore remained registered. Recent service warnings were reviewed; the supplied excerpt did not show backup or storage failures.

The cache usage figures represent local filesystem capacity, not the remote object-store capacity or an independent backup. This check does not independently revalidate remote backup objects or a restore from them.

## H7.4: Native alerting

The earlier backup-management phase configured and tested native PVE and PBS notification targets. H7 confirmed the physical hosts' SMART daemon configuration includes local root mail and the system notification runner. Proxmox routes local system mail with unknown severity; the existing failure matcher includes this severity in addition to warnings and errors.

The PBS interface showed an enabled notification target and failure matcher, with the default matcher disabled. The new target-delivery and matcher tests were not recorded in H7; earlier tests remain the delivery evidence. NAS and UniFi native alert delivery and remaining logging settings were not independently verified. No induced hardware, service or backup failure was recorded.

## Acceptance and remaining validation

The local journal policy is deployed, and the original automated PVE and manual PBS health checks passed. The remaining checks include:

- Test the local root-mail notification path on each PVE host, confirm PBS matcher and target delivery, and review NAS and UniFi notification delivery.
- Review remaining NAS and UniFi logging settings, audit collection, capacity trends and device-specific health warnings.
- Continue the deferred recovery exercises recorded in the [backup validation record](proxmox-backup-validation.md).

The [Ansible procedure](../ansible/README.md#logging-and-health-verification) describes the repeatable checks. Actual deployment values, detailed measurements, identities, notification destinations and operational output remain private.
