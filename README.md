# CCNA Enterprise Network – Delta Tech

A realistic multi-site enterprise network designed, configured, secured, and verified in **Cisco Packet Tracer**, connecting a Head Office (HQ), two branches (BR-A & BR-B), a DMZ Web Server, and an ISP.

## Network Topology
![Network Topology](topology.png)

## Project Diagram
![Project Diagram](Project_Diagram.jpeg)

## IP Addressing & VLSM Plan (`10.10.0.0/23`)
| Segment | Network | Gateway / IPs | Hosts |
| :--- | :--- | :--- | :--- |
| **HQ Users** | `10.10.0.0/25` | `10.10.0.1` (HSRP VIP) | 120 |
| **Branch A** | `10.10.0.128/26` | `10.10.0.129` | 60 |
| **Branch B** | `10.10.0.192/27` | `10.10.0.193` | 28 |
| **DMZ (Web Server)** | `10.10.0.224/27` | `10.10.0.225` | 20 |
| **HQ1 - BR-A Link** | `10.10.1.0/30` | `.1` / `.2` | P2P |
| **HQ2 - BR-B Link** | `10.10.1.4/30` | `.5` / `.6` | P2P |
| **BR-A - BR-B Link** | `10.10.1.8/30` | `.9` / `.10` | P2P |
| **ISP Links** | `200.1.1.0/30`, `200.1.1.4/30` | Public | ISP |
| **Public NAT Block** | `200.1.1.8/29` | Static: `.10`, Pool: `.11-.14` | Public |

## Key Technologies Implemented
* **Routing:** Migrated from RIPv2 to **OSPF (Area 0)** with manual Router-IDs, passive interfaces, `default-information originate`, and a branch ring topology for redundancy. Configured default route & floating static route (AD 120).
* **High Availability:** **HSRP** on HQ1 (Active, Priority 110, Preempt) & HQ2 (Standby) with ISP link tracking.
* **Services:** **DHCP Server** with exclusions on HQ1/BR-A, **DHCP Relay** (`ip helper-address`) for BR-B, and **NTP** with authentication & logging timestamps.
* **NAT / PAT:** Static NAT for DMZ Web Server (`10.10.0.226` -> `200.1.1.10`), Dynamic NAT pool for management, and PAT (overload) for users.
* **Security & Hardening:** Extended & Standard ACLs (DMZ HTTP/HTTPS only, blocking external pings, VTY restricted to HQ), **SSH v2**, disabled CDP on ISP link, OSPF authentication, and login block-for.
* **Backup & Recovery:** Router running-configs and IOS backed up and verified via **TFTP Server** in the DMZ.

## Repository Contents
* `Delta_Tech.pkt` – Cisco Packet Tracer project file.
* `CCNA_Delta_Tech_Project.pdf` – Full project documentation and testing checklist.
* `/Configs` – Running configuration text files for all routers (`BR-A`, `BR-B`, `HQ1`, `HQ2`, `ISP`).

## Verification & Testing
* Full end-to-end ping reachability across HQ and Branches.
* Branch B HTTP access to DMZ Web Server succeeds; ping/Telnet blocked by ACL.
* HSRP failover verified by shutting down HQ1 ISP interface.
* OSPF rerouting verified through BR-B upon HQ1–BR-A link failure.
* Config restoration tested after `erase startup-config` via TFTP.
*
