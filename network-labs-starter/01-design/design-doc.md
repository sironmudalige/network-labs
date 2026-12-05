# Acme Lanka: network design (Stage 1)

Author: Obada Mudalige Siron Sandes · Date: 29/11/2026 · Status: draft

> **How to use this template.** Replace every [bracketed part] and every *italic hint* with your own words. Keep the finished document to about 2 pages. Short sentences are better than long ones. Write the Summary last.

## 1. Summary

*Three sentences: what the company is, what you designed, and the two most important decisions.*

## 2. Requirements

| # | Requirement | How the design meets it |
|---|---|---|
| R1 | Three sites: HQ (Colombo), Kandy, Galle | |
| R2 | Each team has its own network (VLAN) | |
| R3 | Guests get an address by DHCP but cannot reach any internal (10.x) network | |
| R4 | Sales cannot reach Finance | |
| R5 | Only IT can reach the switch management addresses | |
| R6 | Every site stays connected if one WAN link fails | |
| R7 | Private addresses only, with 10.20.0.0/16 and 10.30.0.0/16 kept free for later | |
| R8 | Every network has room to grow | |
| R9 | DHCP for users, fixed addresses for servers and devices | |
| R10 | Everything is written down: diagram, IP plan, configs and test results | |

## 3. Design overview

*Insert your diagram. Then write five lines: the sites, the devices at each site, how the sites are linked, and which routing protocol you use.*

![Topology](diagrams/topology.png)

## 4. IP plan

*Link to `ip-plan.md` or paste the table. Explain the three rules you used: biggest networks first, gateway is the first usable address, and blocks kept free for later (10.20.0.0/16 data center, 10.30.0.0/16 cloud).*

## 5. VLANs and security zones

| VLAN | Name | Who is in it | Rule |
|---|---|---|---|
| 10 | Sales / Staff | | |
| 20 | Finance | | |
| 30 | IT | | |
| 40 | Managers | | |
| 50 | Servers | | |
| 60 | Guest | | |
| 99 | Device management | | |

*Explain the three access lists (SALES-IN, GUEST-IN, MGMT-OUT) in plain words. Say why each one is on that interface and in that direction.*

## 6. Routing and redundancy

*Why OSPF and not static routes? What happens when the HQ-Galle link fails? Point to the result of your failover test.*

## 7. Services

*DHCP on each site router, the internal DNS server at HQ (give its address), fixed addresses for servers and devices.*

## 8. Management and operations

*The management VLAN, who can reach it, how you back up configs today (by hand) and how that will change in Stage 3.*

## 9. Decisions

| Decision | Options I considered | What I chose and why |
|---|---|---|
| Inter-VLAN routing | Router-on-a-stick, or a Layer 3 switch | |
| Routing between sites | Static routes, or OSPF | |
| Guest isolation | Access list on the router, or a separate firewall | |
| Address plan | One flat block, or small blocks per site | |

## 10. Risks and open issues

| Risk | Why it matters | What I would do |
|---|---|---|
| One router per site | If a router fails, the whole site is offline | Add a second router and a first-hop redundancy protocol |
| Access lists do not remember connections | They are easy to get wrong, and replies can be blocked by mistake | Use a stateful firewall in a later stage |
| Routers are not protected from remote login by anyone on the network | Anyone who reaches a router address can try to log in | Limit remote login to the IT subnet |
| Native VLAN, port security and DHCP snooping are not configured | Attacks on the switch layer are possible | Add a hardening checklist |
| Unused switch ports are open | Someone can plug in a laptop | Shut them down |
| Configs are changed by hand | Mistakes are easy and there is no history | Automate with templates and Git (Stage 3) |

*Add at least two risks of your own.*

## 11. Test results

*Link to `tests.md`. Write three sentences: what passed, what failed first, and what you fixed.*

## 12. What comes next

| Stage | What it adds |
|---|---|
| 2 | Two internet providers and BGP (Containerlab and FRRouting) |
| 3 | Automation: backups, templates and tests |
| 4 | Monitoring, a game day and a post-mortem |
| 5 | A data-center fabric with VXLAN and BGP EVPN |
| 6 | An AWS VPC joined to the company by VPN |
