# network-labs: the network of Acme Lanka (a made-up company)

I am Obada Mudalige Siron Sandes, a final-year BSc IT student (Computer Systems and Network Engineering) in Sri Lanka. This repo tells one story: a made-up company called **Acme Lanka** grows, and I design, build and run its network in six stages. Each stage is a small lab that I finish, test and write up.

Everything here is made up. There is no real company data, and all addresses are private.

## The six stages

| Stage | What happens to the company | What I build | Status |
|---|---|---|---|
| [1: Design](01-design/) | Acme Lanka opens a head office in Colombo and branches in Kandy and Galle | IP plan, VLANs, OSPF, ACLs, DHCP and a design document (Packet Tracer) | In progress |
| [2: BGP edge](02-bgp-edge/) | It signs with two internet providers | A BGP edge with failover (Containerlab and FRRouting) | Not started |
| [3: Automation](03-automation/) | Changes keep breaking things | Config backups, templates and tests (Python and Git) | Not started |
| [4: Monitoring and incident](04-monitoring-incident/) | An outage happens | Monitoring, alerts, a game day and a post-mortem | Not started |
| [5: Data-center fabric](05-dc-fabric/) | The online shop needs a data center | A leaf-spine fabric with VXLAN and BGP EVPN | Not started |
| [6: Hybrid cloud](06-hybrid-cloud/) | Some services move to AWS | An AWS VPC joined to the company by VPN (Terraform) | Not started |

## Rules that tie the stages together

- **One address plan.** Offices use 10.10.0.0/16 (Stage 1 uses only 10.10.0.0/23). The data center uses 10.20.0.0/16 and the cloud uses 10.30.0.0/16.
- **One AS number.** Acme Lanka uses the private AS 65010. The two providers in Stage 2 use 65101 and 65102.
- **Same names.** Sites are HQ, KAN (Kandy) and GAL (Galle). Routers are R-HQ, R-KAN and R-GAL. Switches are SW-HQ, SW-KAN and SW-GAL.
- **Same VLAN numbers.** 10 users (Sales or Staff), 20 Finance, 30 IT, 40 Managers, 50 Servers, 60 Guest, 99 Device management.
- **Every stage stands alone.** Each folder has its own README, configs, tests and a "what broke and how I fixed it" table.

## Tools

Cisco Packet Tracer, Containerlab, FRRouting, Docker, Python, Git, AWS, Terraform.

## How to read this repo

Open a stage folder and read its `README.md` first.
