# Homelab network architecture

This document explains how the homelab network is laid out, what each network is responsible for, and how traffic is supposed to move between them. It is written for someone who needs to understand the design without first knowing every UniFi setting or Proxmox interface name.

The homelab uses a UniFi Cloud Gateway Ultra for routing and firewall policies, a managed switching network for VLAN connectivity, and Proxmox for virtual machines and containers. The network is organized around the role and trust level of a system. A physical host, the virtual machines running on it, and the person administering it do not automatically belong on the same network.

Some parts of this design are already in use. Others, particularly Kubernetes and the security lab, are planned. The dedicated cluster transport network carries Corosync traffic for the operational Proxmox cluster. The addresses and SSID names shown here are illustrative. The tables describe intended network roles and policies rather than a live configuration export.

## How the design is organized

The network separates the systems used to run the homelab from the workloads and devices that use it. Management contains the administrative interfaces for Proxmox and UniFi. Services and Storage hold applications and backup systems, while Trusted Devices, Guest and IoT separate personal and less-trusted clients. Kubernetes and the Security Lab have their own networks because they introduce different traffic and isolation requirements.

A VLAN determines which local network a device joins. UniFi routes and filters connections between those networks, while Proxmox can attach individual VMs and containers to different VLANs over one physical connection. The device or application receiving the traffic still handles its own authentication and permissions. These responsibilities are separate, so putting a workload on the correct VLAN is only one part of controlling access.

## Diagram 1: the logical network

```mermaid
flowchart TB
    internet["Internet"] --> gateway["UniFi Cloud Gateway Ultra<br/>Routing, firewall, DHCP"]
    gateway --> switching["Managed switching<br/>Native and tagged VLANs"]

    switching --> hosts["Proxmox hosts<br/>Management VLAN 10"]
    hosts --> compute["K3s node VMs<br/>Kubernetes VLAN 50 (planned)"]
    hosts --> services["Development and automation guests<br/>Services VLAN 60"]
    hosts --> backups["Backup guests<br/>Storage VLAN 70"]
    switching --> nas["QNAP NAS<br/>Storage VLAN 70"]

    switching --> ap["U7 Lite access point<br/>Management VLAN 10"]
    ap --> trusted["Approved client devices<br/>Trusted VLAN 90"]
    ap --> guest["Guest Wi-Fi<br/>Guest VLAN 20"]

    switching --> other["Other devices<br/>Storage, Services, IoT or Security Lab"]
```

The diagram is logical. It shows which networks the systems use, not a complete cable map. A VM can use a different VLAN from its Proxmox host, and devices on the same VLAN may communicate directly without going through the gateway firewall.

## How the networks are divided

Each VLAN has a job. This is more useful than creating a separate VLAN for every application, but it also avoids putting administration, automation, storage, and personal devices into one shared network.

| VLAN | Network | Subnet | What belongs here |
| --- | --- | --- | --- |
| 1 | Default | `10.200.1.0/24` | Existing network kept for transition and compatibility; not the preferred home for new infrastructure. |
| 10 | Management | `10.200.10.0/24` | Proxmox host management and UniFi infrastructure management. |
| 20 | Guest | `10.200.20.0/24` | Guest Wi-Fi clients that need internet access, not private homelab access. |
| 30 | Security | `10.200.30.0/24` | Older network being emptied or reviewed as devices move to their intended segments. |
| 40 | VPN | `10.200.40.0/24` | Existing legacy network whose role and dependencies must be reviewed before changing it. |
| 50 | Kubernetes | `10.200.50.0/24` | Planned K3s control-plane and worker VM interfaces. |
| 60 | Services | `10.200.60.0/24` | Development VMs, Hermes, the Raspberry Pi, DNS and other supporting applications. |
| 70 | Storage | `10.200.70.0/24` | Proxmox Backup Server, the QNAP NAS and future storage endpoints. |
| 80 | Security Lab | `10.200.80.0/24` | Isolated scanning tools, test targets and security experiments. |
| 90 | Trusted Devices | `10.200.90.0/24` | Personal laptop, phone and other approved client devices. |
| 100 | IoT | `10.200.100.0/24` | Smart devices that should not share access with infrastructure administration. |
| 110 | Cluster Transport | `10.200.110.0/24` | Dedicated network for Corosync transport; peer connectivity verified after formation. |
| 120 | DMZ | `10.200.120.0/24` | Created for a possible future public-facing boundary; unused until there is a real need. |

The example addresses use the `10.200.x.0/24` scheme. The VLAN number does not need to match the subnet number. The network's purpose, routing and firewall policy determine its role.

Three groups are worth distinguishing:

**Infrastructure networks** contain systems that administer or operate the homelab: Management, Kubernetes, Services and Storage. Their permissions differ because backing up a VM, running an automation agent and managing the hypervisor are different levels of trust.

**Client networks** contain devices that use services: Trusted Devices, Guest and IoT. A personal laptop may need selected administration access, but a phone or guest device does not need an open path to every server.

**Controlled testing and transition networks** cover the Security Lab and the older Default, Security and VPN networks. The security lab is meant to contain experiments. The older networks stay in place only while their dependencies are understood and migrated.

## The firewall boundary

The Cloud Gateway Ultra handles routing between VLANs and applies UniFi's zone-based firewall policies. The intended model is to deny new connections between unrelated zones and then allow the specific traffic a system needs.

For example, the Proxmox host needs to connect to Proxmox Backup Server to write backups. That is an expected connection from Management to Storage. An IoT device initiating a connection to the hypervisor is not expected and should be blocked. A development VM may need outbound access for package updates and development tools, but it should not automatically gain administrator access to the host it runs on.

| Traffic | Intended decision | Reason |
| --- | --- | --- |
| Designated admin laptop to Proxmox management | Allow approved management ports | The operator needs to administer the host. |
| Proxmox host to Proxmox Backup Server | Allow backup service connections | The host needs to send backups to Storage. |
| Authorized Proxmox hosts to NAS | Allow NFSv4.1 connections | The hosts need shared access to installation media and templates. |
| Trusted devices to approved service dashboards | Allow required application ports | Users need services, not unrestricted server access. |
| Services or Kubernetes to DNS and required storage | Allow documented dependencies | Applications need infrastructure to run. |
| Guest or IoT to Management | Deny by default | These devices have no general reason to manage infrastructure. |
| Security Lab to other internal networks | Deny by default; allow specific authorized targets | Testing should not reach the rest of the network by accident. |
| Storage to unrelated internal networks | Deny unnecessary new connections | Backup systems should have limited lateral access. |

These are policy decisions, not a claim that every corresponding UniFi rule has already been verified. The effective firewall zone matrix and rules are the source of truth for the deployed behavior.

There are two boundaries that are easy to miss. First, traffic **to the gateway itself** is different from traffic routed **through** the gateway. DNS, DHCP and access to the UniFi management interface need their own policy consideration. Second, two devices communicating on the same VLAN usually do not cross the gateway firewall at all. Host firewalls, service authentication and container or workload controls still matter.

### Proxmox host firewall

The Proxmox host firewall uses the nftables backend on all three hypervisors. The datacenter configuration defines shared policy, while node-level configuration selects the backend, controls host enforcement and allows individual hosts to have different requirements.

| Traffic | Intended host policy |
| --- | --- |
| Authorized administrative clients | Permit required SSH and HTTPS management traffic |
| Cluster management and Corosync | Preserve Proxmox's generated allowances and the dedicated transport network |
| Authorized emergency overlay access | Permit the management traffic required on the designated host |
| Established or related connections | Permit return traffic through connection tracking |
| Other unsolicited inbound traffic | Drop, subject to the built-in protocol exceptions |
| Outbound traffic | Allow under the initial policy |

The generated Proxmox rules include management and cluster exceptions that are evaluated before the custom shared policy. Inspecting the actual ruleset matters because an allow rule in the shared configuration does not describe every permitted path. UniFi remains responsible for filtering routed traffic between VLANs.

The initial deployment focused on host filtering. Guest firewall policies and Kubernetes network policies serve different purposes and will be managed as the workloads require them. The rollout and validation are documented in the [security validation record](../../docs/proxmox-security-validation.md).

## Diagram 2: where network controls apply

```mermaid
flowchart TB
    placement["VLAN placement<br/>Management, Services, Storage and client networks"]
    gateway["UniFi zone firewall<br/>Inter-VLAN routing and gateway access"]
    hosts["Host firewalls and service authentication<br/>Endpoint and same-VLAN access"]
    remote["Tailscale and WireGuard<br/>Remote access policies"]
    k3s["K3s workloads (planned)"]
    cilium["Cilium (planned)<br/>Pod networking and network policy"]

    placement -->|"Traffic crossing VLANs"| gateway
    placement -->|"Traffic reaching an endpoint"| hosts
    remote -->|"Overlay access to endpoints"| hosts
    k3s --> cilium
```

This diagram shows which layer is responsible for each kind of control, not a required packet path. UniFi enforces rules when traffic crosses routed VLAN boundaries, but local traffic within one VLAN can reach another device without passing through the gateway. Host firewalls and application permissions still apply there. Tailscale and WireGuard add their own access paths, and Cilium will handle workload policies inside Kubernetes when that cluster is deployed.

## How Proxmox uses the network

Proxmox sits on Management VLAN 10 because it controls the physical machine and the workloads running on it. The VM or container hosted by Proxmox can have a different role and therefore a different VLAN.

The physical Proxmox connection uses a VLAN-aware bridge. Management can be the switch port's native, untagged VLAN, while guest networks such as Services 60 and Storage 70 travel over that same connection with VLAN tags. Proxmox assigns the tag to each VM or LXC network interface. This keeps the host's administration interface separate from a development machine or backup service without requiring a physical cable for every guest.

This is also why the design does not put all Proxmox guests on Management. A coding VM running external dependencies and AI tooling has a different risk profile from the hypervisor. It should be able to do its work without inheriting the host's administrative network permissions.

The current Services placement is intended for ordinary development and automation systems, including `dev-workstation`, Hermes and the Raspberry Pi. A deliberately untrusted scanner or test target belongs in Security Lab VLAN 80 instead. Putting an agent inside a container or an OpenShell sandbox does not automatically put it on a separate VLAN. The VM's network and its host-level containment still need to be configured.

## How Wi-Fi uses the network

The U7 Lite is managed on VLAN 10, while its wireless clients can join other VLANs. The example SSID `Trusted-WiFi` represents the network for approved client devices on Trusted Devices VLAN 90. Guest Wi-Fi uses Guest VLAN 20.

The access point's switch connection therefore carries more than one network: its own management network and the tagged networks used by its SSIDs. This is normal for an access point and is separate from how clients authenticate to the Wi-Fi network.

Enterprise Wi-Fi authentication can assign a VLAN through RADIUS independently of the SSID's default network. During the network migration, I verified why both assignments need to agree. An incorrect RADIUS VLAN assignment can place a client on a different network from the one shown in the SSID settings.

## Storage is a separate boundary

Proxmox Backup Server belongs to Storage VLAN 70. Proxmox connects to it across the gateway using the backup service rather than treating the backup system as another management workstation. PBS connectivity, application backups and a guest restore have been tested. The [Proxmox architecture](../proxmox/README.md#backup-and-recovery) describes the recovery design.

The QNAP NAS also belongs to Storage VLAN 70. Its NFS export is restricted to the Proxmox hosts through UniFi, QuFirewall and NFS host permissions. Permanent Proxmox storage registration is complete. TCP 2049 connectivity was verified again from every host after the host firewall rollout. Cross-node write and read tests then confirmed access through the Proxmox-managed NFS mounts. The [storage architecture](../storage/README.md) explains how the NAS handles file storage, snapshots and its own off-site backups.

This separation limits who can reach storage and backup interfaces. It does not provide hardware redundancy. The PBS VM and local cache reside on the desktop, while completed workload backups reside in object storage. Recovering after a desktop failure requires rebuilding PBS and reconnecting to that datastore. An encrypted configuration export is stored independently of the desktop; see the [backup and recovery procedure](../../docs/proxmox-backup-recovery.md).

## Kubernetes adds another networking layer

K3s will run in VMs on the Proxmox hosts, with the node interfaces on Kubernetes VLAN 50. UniFi will see and route traffic to those node interfaces. Inside the cluster, Cilium will provide pod networking and can enforce Kubernetes network policies between workloads. Tetragon is being considered for runtime visibility and security events.

A Kubernetes pod does not need its own UniFi VLAN. The gateway controls the broader node and subnet boundary; Cilium controls workload traffic inside the cluster. These controls solve related but different problems.

The dedicated Cluster Transport VLAN carries live Corosync traffic. The [Ansible preflight](../../ansible/README.md#cluster-preflight) checked interface addresses, route selection, ICMP peer reachability and Management SSH port availability before formation. Live validation subsequently confirmed all six directed KNET peer connections over UDP on Link 0. The [cluster validation record](../../docs/proxmox-cluster-validation.md) describes those results and controlled shutdown tests. These checks do not establish sustained latency under load. A VLAN on the same NIC does not add link redundancy or guarantee low latency under congestion. Physical network capacity and the cluster design still determine whether a dedicated transport network is worthwhile.

## Remote access and overlay networks

Tailscale and existing WireGuard connections are overlay access paths. The design retains a narrowly scoped Tailscale path for emergency hypervisor administration, separate from the remote access paths used by individual workloads. Overlay authorization and destination host firewall policy both matter, because Tailscale and Proxmox manage their own filtering. The emergency path depends on the hypervisor and its network being available; it is not independent out-of-band management.

During H5, PBS was connected to Tailscale for remote administration, while normal PVE backup traffic remained on the storage network. The intended design uses a separate service identity for PBS, with administrative access and no workload-initiated connections. Effective policy and host firewall checks remain important because the overlay terminates at the destination rather than crossing the usual routed VLAN boundary. An obsolete subnet route approval was removed from the overlay configuration; subnet routing is not being expanded as part of this review.

VPN identity and access controls, subnet routes and destination host rules still need to be considered. Depending on how an overlay connection terminates, some traffic may not pass through the same UniFi inter-VLAN policy path as a normal LAN client. The existing UniFi network *named* `VPN` (VLAN 40) is also not the same thing as the built-in UniFi VPN firewall zone or the Tailscale overlay.
