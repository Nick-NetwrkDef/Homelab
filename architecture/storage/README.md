# Storage and the NAS

I use local SSDs for active guest disks, a QNAP NAS for shared files and Proxmox Backup Server (PBS) for guest recovery. Losing access to the NAS can interrupt an installation. Guests with all disks on local storage can keep using those disks.

## Prepare the QNAP

1. Place the NAS on the [Storage network](../network/README.md), give it a stable address and restrict HTTPS administration to approved devices. Create a named administrator, enable MFA and test recovery access before disabling the built-in administrator. Turn off unused services and keep administration off the public internet.
2. Check both disks before creating a RAID 1 pool on empty drives. Plan around one drive's usable capacity. A mirror can survive a single disk failure, but it also mirrors deletions. Reserve pool space for snapshots.
3. Create a thick, encrypted data volume to reserve its capacity. Store the recovery key independently. Automatic unlock restores service after a restart but offers less protection if someone steals the whole appliance.
4. Give QuLog a separate thin volume so frequent log writes stay outside the main snapshot schedule. Monitor the shared pool as well as each volume. Schedule SMART checks, disk and malware scans, and configure Notification Center for capacity, security and job failures.

## Create the library

Create a dedicated share for replaceable ISO images and container templates. Enable NFS and restrict read/write access to the three hypervisors' management addresses in the export, QuFirewall and UniFi. Confirm a permitted host can reach the service and an unauthorized client cannot. QuFirewall also covers clients on the same VLAN.

Use root squashing and give the mapped identity the permissions needed to create library files. AUTH_SYS trusts user and group IDs supplied by clients. Root squashing limits remote root privileges but provides neither transport encryption nor strong client authentication. Keep the network and host allowlists narrow.

After cluster formation, [register the library once](../../docs/proxmox-setup.md#register-the-library). Proxmox manages the mounts. Restrict content to ISOs and LXC templates. Use a separate export and permissions if another application needs shared files.

## Protect configuration files

| Failure | Recovery path |
| --- | --- |
| Accidental edit | Schedule daily snapshots of changed data and thin older points to weekly and monthly copies. Restore to another path first. |
| Appliance loss | Export QTS settings after changes and back up selected files with HBS 3. A settings export alone cannot recover share contents. |
| Lost guest or PBS host | Use the [PBS recovery guide](../../docs/proxmox-backup-recovery.md). The NAS holds an encrypted configuration copy, separate from guest snapshots. |

Create a restricted configuration share. Include QTS exports and the [encrypted PBS archive and checksum](../../docs/proxmox-backup-recovery.md#independent-configuration-backup). Schedule a daily, encrypted HBS backup to a separate Wasabi destination. Exclude replaceable media and the live PBS cache. Keep HBS recovery credentials elsewhere.

Check filters and task results. Restore a recent copy to a new directory and verify its checksum and decryption. If using Object Lock, inspect retention on actual objects and review lifecycle rules. Bucket support alone says little about a particular file.

After a planned restart, confirm the mirror and volumes are healthy, the data volume unlocks, access restrictions persist, and the library, logging and HBS schedule still work.

[QTS documentation](https://docs.qnap.com/) · [Troubleshooting](../observability/README.md)
