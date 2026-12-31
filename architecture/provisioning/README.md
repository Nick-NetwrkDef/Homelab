# Infrastructure provisioning

Now that the cluster is formed and secured, I want to create new guests consistently from code. Phase 4A defines the architecture, and the [OpenTofu sandbox foundation](../../opentofu/README.md) provides the first root module. Remote state integration, templates, provisioning permissions and the automation controller remain pending. All names, IDs, addresses and resource allocations below are examples. Keep real deployment inputs outside the public repository.

## Give each tool one responsibility

| Component | Responsibility |
| --- | --- |
| UniFi, NAS and PBS | Existing manual administration and recovery procedures |
| Proxmox hosts | Cluster operations and [host Ansible playbooks](../../ansible/README.md) |
| Existing guests | Continue their existing management; do not import them into the initial provisioning stacks |
| OpenTofu | New VM hardware, placement, virtual NICs and lifecycle |
| Cloud-init | Initial guest hostname, network and SSH access |
| Ansible | Guest OS configuration, security baseline and standalone services |
| Kubernetes | Containerized applications in later phases |

Use the [BPG Proxmox provider](https://github.com/bpg/terraform-provider-proxmox). Pin tested tool and provider versions and keep the dependency lockfile in Git. Put reusable provisioning code under `opentofu/modules/proxmox-vm/` and independent root configurations under `opentofu/stacks/`. Keep guest roles and inventories separate from hypervisor administration in `ansible/`. Generate guest inventory from non-secret OpenTofu outputs; run Ansible as its own step.

## Choose guest placement

Before allocating resources, inspect the actual cluster and the destination host:

```bash
# On a quorate PVE node
pvesh get /cluster/resources --type vm

# On the intended destination
free -h
pvesm status --storage local-lvm
lvs -o vg_name,lv_name,lv_size,data_percent,metadata_percent
```

Budget host overhead and the configured memory of guests that may run concurrently. For example, a hypothetical host with 24 GiB usable memory, 4 GiB for the hypervisor, 8 GiB for existing workloads and 6 GiB for a new VM leaves 6 GiB of headroom. A stopped guest does not consume its configured runtime memory, but its disks still occupy space. Account for thin-pool growth and future restoration capacity. Recheck the budget before starting parked workloads.

Place the first disposable test VM and the future automation controller on hosts with sufficient spare capacity. Reserve resources on each host for a future three-member K3s cluster. The SSD pools are local, so a cluster membership decision does not make guest disks highly available. Plan to restore or rebuild a guest after host loss, and verify CPU compatibility before migration. See the [Proxmox architecture](../proxmox/README.md#place-the-guests).

## Standardize the VM

Use a short `role-number` hostname such as `controller-01`. Reserve cluster-wide ID ranges that do not collide with existing guests. An example allocation is:

| Example VMID range | Purpose |
| --- | --- |
| 1000–1099 | Infrastructure controllers |
| 2000–2099 | Kubernetes machines |
| 3000–3099 | Standalone applications |
| 7000–7099 | Disposable provisioning tests |
| 9100–9199 | Versioned templates |

Use resource pools for controllers, Kubernetes, applications, test guests and templates. Pools can help scope Proxmox authorization; they do not replace network segmentation. Test permissions on both allowed and unrelated resources.

The intended guest baseline is Ubuntu Server 26.04 LTS from an [official release cloud image](https://cloud-images.ubuntu.com/releases/26.04/release/). Choose the standard amd64 image and a common virtual CPU model compatible with the intended hosts. Start with Q35, UEFI, VirtIO SCSI, VirtIO networking, a VLAN-aware bridge and local VM storage. Test these defaults before using them for persistent infrastructure.

Build node-local templates from the same versioned image and verify the signed checksum. Give each template a unique ID and record the image version and provenance. Use full clones so deployed disks do not depend on the template. Test boot, disk expansion, cloud-init, SSH and QEMU guest agent readiness. Never put reusable machine identities, private keys or credentials into a template.

For each new VM, explicitly define its host, ID, CPU, memory, disk, network tag, static address, DNS, startup policy and backup requirements. Coordinate the addresses with [network configuration](../network/README.md#plan-an-automation-network). Initialize a non-root automation login with an appropriate sudo policy, use separate guest SSH keys and disable root SSH login. Add persistent guests to the [backup policy](../../docs/proxmox-backup-recovery.md#backup-policy); disposable tests need no scheduled backup.

## Keep state outside the cluster

OpenTofu state maps code to real resources. It contains infrastructure identifiers and may contain sensitive attributes. I chose a dedicated AWS account and S3 backend so loss of the lab does not also prevent recovery of its provisioning state.

Bootstrap the backend independently from the Proxmox stacks. Choose an AWS region locally, create a dedicated S3 Standard bucket and use independent state objects for each resource lifecycle. For example:

| Example state object | Purpose |
| --- | --- |
| `pilot/state.tfstate` | Disposable provisioning tests |
| `controller/state.tfstate` | Automation controller |
| `k3s/state.tfstate` | Future Kubernetes VMs |
| `applications/state.tfstate` | Future standalone services |

Enable public-access blocking, versioning, server-side encryption and [native S3 state locking](https://opentofu.org/docs/language/settings/backends/s3/). Restrict IAM access by stack and distinguish state reads and lock management from state writes. Prevent routine deletion of retained state versions; lifecycle rules must allow lock cleanup. Use MFA, independent account recovery and budget alerts.

Use [OpenTofu state and plan encryption](https://opentofu.org/docs/language/state/encryption/) with a distinct customer-managed AWS KMS key per active stack. Protect the keys from deletion while retained state depends on them. Test restoring a disposable state version and accessing it with independent recovery credentials. Store actual bucket names, identifiers, keys, credentials, state and saved plans outside Git. Follow the [configuration conventions](../../docs/configuration.md).

Maintain read-only Proxmox discovery access and grant a separate deployment identity only the required permissions. Verify TLS using a trusted CA. Scope VM and datastore operations to intended resources; test that existing guests, cluster settings and other privileges remain outside the deployment identity's control. Avoid hypervisor SSH for operations supported by the API.

## Control deployments

Keep the administrative workstation as the bootstrap and recovery controller. Once provisioning works, create a dedicated automation VM on the [automation network](../network/README.md#plan-an-automation-network) with OpenTofu, Ansible and a GitHub Actions runner. The automation controller must not be responsible for replacing itself; keep its own provisioning stack independently manageable from the workstation.

```mermaid
flowchart TD
    PR["Pull request"] --> V["Hosted validation"]
    V --> M["Review and merge"]
    M --> P["Trusted runner plan"]
    P --> A{"Operator approves plan"}
    A -->|Approved| D["Apply"]
    A -->|Rejected| S["Stop"]
    D --> C["Cloud-init and Ansible"]
    C --> H["Health verification"]
```

1. Run formatting, validation, dependency and infrastructure security checks, Ansible syntax checks and Gitleaks on hosted pull request runners. Pin dependencies. Do not run unreviewed code on a runner with access to the lab.
2. On a dedicated runner associated only with an authorized private deployment workflow, plan from a reviewed main revision using scoped discovery credentials. Keep saved plans encrypted and sensitive output private.
3. Require explicit authorization of the exact stack, commit and plan. Use an operator-triggered apply workflow when native deployment review gates are unavailable; this is not an independently enforced reviewer gate. Reject stale plans, serialize operations with state locks and separately review changes that delete or replace infrastructure.
4. Apply with a scoped deployment identity, wait for cloud-init, then configure and verify the guest with Ansible. Stop on failures and inspect the actual state before retrying. Run scheduled drift detection without automatic remediation.

Use GitHub Actions OIDC for short-lived AWS credentials and restrict trust to authorized workflows and scopes. Test the separation of planning and deployment credentials. Keep operator recovery credentials independently secured and inject guest SSH and API credentials only into authorized jobs. A dedicated secrets service can be evaluated later. The public example repository does not need access to the live runner.

## Implementation order

| Stage | Scope and acceptance |
| --- | --- |
| 4A | Provisioning architecture and decisions complete |
| 4B | In progress: [project foundation](../../opentofu/README.md) established; configure the remote backend and verify TLS, state locking and recovery next |
| 4C | Define and test least-privilege provisioning access |
| 4D | Prepare and validate Ubuntu cloud-image templates |
| 4E | Plan, provision, modify, detect drift, destroy and recreate a disposable VM |
| 4F | Configure a Linux guest baseline with idempotent Ansible roles |
| 4G | Deploy the automation controller, configure its restricted network access and implement the controlled pipeline and drift detection |
| 4H | Verify recovery, backup selection and readiness for Kubernetes |

Start with the [OpenTofu foundation](../../opentofu/README.md) and complete remote backend integration before proceeding to 4C; do not assume the planned components above already exist.
