# Network design

A development VM and its hypervisor share a cable. They have different access requirements. I put the host on Management and tag each guest for its job. UniFi controls connections between networks, while host firewalls and service permissions also cover traffic that stays on one VLAN.

```mermaid
flowchart TB
    gw["UniFi gateway"] --- sw["Managed switch"]
    sw --- ap["Access point"]
    ap --- clients["Trusted and Guest Wi-Fi"]
    sw --- bridge["Proxmox bridge vmbr0"]
    bridge --- host["Management · native"]
    bridge --- link["Corosync · tagged"]
    bridge --- guest["Guest NICs · tagged by role"]
    sw --- nas["NAS · Storage"]
```

## Configure the networks

These VLANs follow the [example inventory](../../ansible/inventories/example/hosts.yml). The example uses `10.200.<VLAN>.0/24`. Pick non-overlapping subnets for your own network.

| VLAN | Role | Placement |
| --- | --- | --- |
| 10 | Management | Hypervisors, switches and access points |
| 110 | Cluster Transport | Corosync peers only |
| 60 / 70 | Services / Storage | Development guests on Services, NAS and PBS on Storage |
| 90 / 20 / 100 | Trusted / Guest / IoT | Approved clients, visitors and appliances in separate networks |
| 50 / 80 / 120 | Kubernetes / Security Lab / DMZ | Separate segments for planned nodes, isolated tests and possible public services |
| 1 / 30 / 40 | Legacy networks | Review dependencies before retiring Default, Security or VPN networks. |

1. Create the networks in UniFi and assign firewall zones. Configure DNS and DHCP for the clients that need them. Reserve stable management addresses. Keep independent console access while changing switch profiles.
2. On each hypervisor port, make Management native and allow tagged transport and the guest VLANs needed there. Attach the physical NIC to a VLAN-aware `vmbr0`. Put the management address and only default gateway on that bridge.
3. Add `vmbr0.110` with its own static /24 address and no gateway. For example, the first host uses `10.200.10.13/24` on the bridge and `10.200.110.13/24` on the subinterface. Run `ip -4 route get 10.200.110.14` there using your peer's address. Expect the transport interface and source, with no gateway. A shared NIC still has a single cable and can become congested.
4. Set the VLAN tag on each guest NIC in Proxmox. Put the NAS port on Storage. Give the access point a management network and allow the tagged client VLANs on its uplink. Check a client's actual address after connecting. A RADIUS assignment can override the SSID's default VLAN.

## Decide which connections to allow

Start with unrelated zones blocked. Add narrow exceptions and allow the corresponding return traffic. Review the effective UniFi matrix and test from the intended client. Treat the following as design rules.

| Source | Destination and purpose |
| --- | --- |
| Approved administrator | SSH and the PVE web UI on TCP 22 and 8006. Allow NAS and PBS management separately. |
| PVE management addresses | PBS on TCP 8007 for backups and the NAS on TCP 2049 for the [shared library](../storage/README.md). |
| Trusted clients and services | Required application ports, DNS, time and updates. Restrict access to the gateway's own services separately. |
| Guests, IoT and lab systems | Deny unsolicited infrastructure access. Isolate test targets and limit visitors to internet access. |

The PVE nftables firewall drops unsolicited inbound traffic by default and allows outbound traffic. Proxmox generates management, cluster and protocol exceptions. Inspect the effective rules alongside the configured ones. [Roll out host filtering](../../docs/proxmox-setup.md#enable-the-host-firewall) one node at a time. Guest filtering is separate.

## Plan an automation network

An infrastructure controller has access to the Proxmox API and to the guests it configures. Give it a separate VLAN so application guests do not inherit those privileges. This is a planned addition in Phase 4; the current example inventory does not configure it.

For example, use an unused VLAN 140, subnet `10.200.140.0/24`, gateway `10.200.140.1` and controller address `10.200.140.25`. These follow the illustrative addressing convention above. Select your own non-overlapping VLAN and subnet, set static infrastructure addresses outside the DHCP allocation, and configure DNS. Allow the tagged VLAN on the hypervisor ports that host the controller. Keep Management native.

| Source | Destination and purpose |
| --- | --- |
| Approved administrator | Controller SSH on TCP 22 |
| Controller | PVE management API on TCP 8006 with verified TLS |
| Controller | Explicitly managed guest addresses on TCP 22 for Ansible |
| Controller | Approved DNS, time, source control, state storage and package services |

Allow return traffic, restrict unrelated inter-VLAN connections and apply both gateway and relevant host or guest filtering. Routine API provisioning should not need hypervisor SSH. Add an exception only if a specific operation requires it and review how it is authenticated.

For a first provisioning test, use a trusted disposable guest on Services (example VLAN 60); do not use it as an untrusted security lab target. Verify the guest VLAN is permitted on the target switch port and authorize SSH from the controller's administrative workstation to that guest. Confirm unused addresses before creating it. Leave Kubernetes network setup to Phase 5. See the [provisioning architecture](../provisioning/README.md) for the controller's deployment sequence.

## Remote administration

Restrict Tailscale emergency access to an approved administrator and the seed's management ports. Give PBS its own overlay identity, limit inbound administration and keep backup traffic on the storage LAN. Review peer permissions, approved routes, any WireGuard paths and the destination firewall. An overlay may bypass the routed VLAN policy. It still depends on a running endpoint, so retain console access.
