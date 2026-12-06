<p align="center">
  <img src="assets/banner.svg" alt="Enterprise Campus Network Lab" width="100%">
</p>

<p align="center">
  <img alt="Cisco Packet Tracer 9.0" src="https://img.shields.io/badge/Cisco%20Packet%20Tracer-9.0-1ba0d7?style=for-the-badge">
  <img alt="CCNA" src="https://img.shields.io/badge/level-CCNA-22d3ee?style=for-the-badge">
  <img alt="Evidence" src="https://img.shields.io/badge/evidence-32%20figures-34d399?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/17%20objectives-completed-a78bfa?style=for-the-badge">
</p>

> A hierarchical, redundant and secured four-floor enterprise network, designed, configured and validated in Cisco Packet Tracer 9.0.
> Part of the [CCNA Learning Path](https://github.com/A-straya/CCNA-Learning-Path).

---

## Topology

<p align="center">
  <img src="assets/topology.svg" alt="Animated network topology" width="100%">
</p>

Every access switch is dual-homed to both cores. Every core connects to both edge routers, and every edge router connects to both ISPs, so there is no single point of failure in the path to the Internet.

## One ping, four hops

<p align="center">
  <img src="assets/packet-journey.svg" alt="Animated packet journey from SALES-PC to 8.8.8.8" width="100%">
</p>

## What is inside

| Layer | Devices | Responsibilities |
|---|---|---|
| Access | 8 × Cisco 2960-24TT | VLAN membership, PortFast, BPDU guard, port-security |
| Core (collapsed distribution) | 2 × Cisco 3650-24PS | SVI inter-VLAN routing, HSRP, OSPF, ACL enforcement |
| Edge / WAN | 2 × Cisco 2911 (EDGE-R2/R3), 2 × Cisco 2911 (ISP-A/B) | NAT overload, default routing, dual ISP |
| Services | DHCP, DNS, MAIL (Server-PT) | Dynamic addressing, name resolution, SMTP/POP3 |
| Wireless | 6 × AccessPoint-PT | WPA2-PSK (AES), one SSID per VLAN |

## Feature map

| # | Objective | Implementation |
|---|---|---|
| 1-3 | Topology, hierarchical design, cabling | Cross-over access to core, straight-through core to edge, serial DCE to ISPs |
| 4 | Basic settings | Hostname, `no ip domain-lookup`, `enable secret`, password encryption, banner |
| 5 | VLANs | VLANs 10-80 + MGMT 99 + parking VLAN 999 (native), 802.1Q trunks, no VTP |
| 6 | Subnetting | `172.16.0.0/16` split into /25 subnets, /30 point-to-point links |
| 7 | Inter-VLAN routing | SVIs on both cores + HSRP, Rapid PVST+ root per VLAN for load balancing |
| 8 | DHCP | Dedicated server `172.16.4.132`, one pool per VLAN, `ip helper-address` relay |
| 9 | SSH | SSH v2, RSA keys, `transport input ssh`, VTY restricted by standard ACL |
| 10 | OSPF | Process 1, area 0, passive SVIs, EDGE-R2 primary default route, EDGE-R3 backup (metric 100) |
| 11 | NAT/PAT | Overload on the ISP-A serial interface, floating static route to ISP-B (AD 10) |
| 12 | ACLs | Standard (VTY, NAT) and extended (inter-VLAN policy) |
| 13 | Port-security | Sticky MAC, max 1, shutdown or restrict depending on device type |
| 14 | Wireless | Six APs bridged into their floor VLAN, WPA2-PSK |
| 15 | Hosts | DHCP clients; DNS `172.16.4.133`; mail for `company.local` with 7 mailboxes |
| 16 | ISP routers | Serial links with clock rate, loopback `8.8.8.8/32` as simulated Internet |
| 17 | Validation | 32 numbered figures, see the report |

## Addressing plan

Each pair of VLANs shares one /24, split into two /25 subnets (126 usable hosts each). In every VLAN: `.1` is the HSRP virtual gateway, `.2` the SVI of CORE-MLS2, `.3` the SVI of CORE-MLS3, and the DHCP pool starts at `.10`.

| VLAN | Name | Network | HSRP active core |
|---|---|---|---|
| 10 | SALES | 172.16.1.0/25 | CORE-MLS2 |
| 20 | MARKETING | 172.16.1.128/25 | CORE-MLS2 |
| 30 | HR-LOGISTICS | 172.16.2.0/25 | CORE-MLS2 |
| 40 | FINANCE-ACCOUNT | 172.16.2.128/25 | CORE-MLS2 |
| 50 | ICT | 172.16.3.0/25 | CORE-MLS3 |
| 60 | ADMIN | 172.16.3.128/25 | CORE-MLS3 |
| 70 | SECURITY | 172.16.4.0/25 | CORE-MLS3 |
| 80 | SERVER-ROOM | 172.16.4.128/25 | CORE-MLS3 |
| 99 | MGMT | 172.16.99.0/24 | CORE-MLS2 |

<details>
<summary>Point-to-point links and servers</summary>

| Link | Network |
|---|---|
| CORE-MLS2 Gi1/0/9 to EDGE-R2 Gi0/0 | 10.0.0.0/30 |
| CORE-MLS2 Gi1/0/10 to EDGE-R3 Gi0/0 | 10.0.0.4/30 |
| CORE-MLS3 Gi1/0/9 to EDGE-R2 Gi0/1 | 10.0.0.8/30 |
| CORE-MLS3 Gi1/0/10 to EDGE-R3 Gi0/1 | 10.0.0.12/30 |
| EDGE-R2 to ISP-A | 203.0.113.0/30 |
| EDGE-R3 to ISP-A | 203.0.113.4/30 |
| EDGE-R2 to ISP-B | 198.51.100.0/30 |
| EDGE-R3 to ISP-B | 198.51.100.4/30 |

| Server | Address |
|---|---|
| DHCP | 172.16.4.132/25 |
| DNS | 172.16.4.133/25 |
| MAIL | 172.16.4.134/25 |
| SRV-PC | 172.16.4.135/25 |

</details>

## Design highlights

- **Load-balanced first hop.** CORE-MLS2 is the spanning-tree root and HSRP active gateway for VLANs 10, 20, 30, 40 and 99. CORE-MLS3 does the same for VLANs 50 to 80, so both cores carry traffic and each backs up the other.
- **Relay-based DHCP.** One dedicated server, one pool per VLAN, selected by the relay address of each SVI.
- **Security by layers.** VTY access limited to the SECURITY and MGMT VLANs, department isolation with extended ACLs, sticky port-security, unused ports shut down in VLAN 999, WPA2 on wireless.
- **Dual-ISP exit.** OSPF default route originated by both edge routers (EDGE-R2 preferred) and a floating static route toward ISP-B.

## Validation summary

| Test | Result |
|---|---|
| VLANs, trunks, spanning-tree root | Demonstrated |
| HSRP active/standby split | Demonstrated |
| DHCP on all 7 user VLANs | Demonstrated (ADMIN-PC fixed, before/after captured) |
| Inter-VLAN routing (SALES to ICT) | Demonstrated |
| ACL blocks SALES to HR | Demonstrated (100% loss) |
| OSPF and default route | Demonstrated on CORE-MLS2, partial on EDGE-R2 |
| NAT/PAT to `8.8.8.8` | Demonstrated (0% loss) |
| SSH allowed from SECURITY, refused from SALES | Demonstrated |
| ISP links | Demonstrated |
| Port-security | Partial |
| WLAN, name resolution, mail exchange, failover | Configured, not captured |

## Known limitations

Documented honestly in section 8 of the report:

- Native VLAN mismatch logged by CDP between the cores and SRV-SW (native 1 on its uplinks).
- EDGE-R2 shows a single OSPF neighbor, so the CORE-MLS3 path is not demonstrated.
- SSH to `172.16.99.11` answered as ICT-SW, which suggests a duplicate management address.
- Port-security capture shows 0 learned addresses.
- NAT is applied toward ISP-A only; a route-map based NAT is needed for translated failover.
- The VLAN 20 label in the original diagram reads `172.168.1.128/25`; the correct subnet is `172.16.1.128/25`.

## Repository layout

```
.
├── README.md
├── assets/
│   ├── banner.svg            # animated header
│   ├── topology.svg          # animated topology with live packet flows
│   └── packet-journey.svg    # animated SALES-PC to 8.8.8.8 walkthrough
└── docs/
    └── Report_Enterprise_Network_Lab_EN.pdf
```

## Possible extensions

IPv6, 802.1X, DHCP snooping with dynamic ARP inspection, EtherChannel between the cores, route-map based dual-ISP NAT.

## Security note

The lab passwords are for a simulated environment only. They are intentionally left out of this README. If you publish the PDF, mask Annex A first.

## Author

**Aya Hathout** · December 2026 · [CCNA Learning Path](https://github.com/A-straya/CCNA-Learning-Path)
