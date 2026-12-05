# Stage 1: Design (Acme Lanka)

**Story:** Acme Lanka opens a head office in Colombo and two branches in Kandy and Galle. I designed the network, built it in a lab and tested it.

## What is in this folder

| File | What it is |
|---|---|
| `design-doc.md` | The 2-page design document |
| `ip-plan.md` | The IP plan |
| `diagrams/topology.png` | Network diagram (source: `diagrams/topology.drawio`) |
| `lab/stage1.pkt` | The Packet Tracer lab |
| `configs/` | The running config of all 6 devices |
| `tests.md` | Test results |
| `screenshots/` | Screenshots of the tests |

## The design in 5 lines

- [Sites and links: what connects to what]
- [VLANs and security zones]
- [Routing and redundancy]
- [Security rules and where they are applied]
- [Management: who can reach the switches]

## How to run it

1. Open `lab/stage1.pkt` in Cisco Packet Tracer.
2. Wait about a minute for OSPF to start.
3. Follow `tests.md` and compare each result with the "Expected" column.

## Results

[3 sentences: how many tests there are, what passed, what you learned from the failover test.]

## What broke and how I fixed it

| Problem | How I checked | Cause | Fix |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## What I would do next

- [Two or three things you would improve, taken from the risks in `design-doc.md`.]
