# Stage 1: IP plan

- Block: 10.10.0.0/16. Stage 1 uses only 10.10.0.0/23 (10.10.0.0 to 10.10.1.255).
- Rules: smallest prefix that fits, biggest networks first, gateway = first usable address.
- Reserved for later stages: 10.20.0.0/16 (data center) and 10.30.0.0/16 (cloud).

## LAN networks (fill in the last three columns)

| Network | Site | VLAN | What it is | Hosts needed | Your prefix | Your network address | Your gateway |
|---|---|---|---|---|---|---|---|
| HQ-SALES | HQ | 10 | Sales team | 100 |  |  |  |
| HQ-FINANCE | HQ | 20 | Finance team | 25 |  |  |  |
| HQ-IT | HQ | 30 | IT team | 25 |  |  |  |
| HQ-MANAGERS | HQ | 40 | Managers | 12 |  |  |  |
| HQ-SERVERS | HQ | 50 | Servers (fixed addresses) | 12 |  |  |  |
| HQ-GUEST | HQ | 60 | Guest Wi-Fi | 50 |  |  |  |
| HQ-NETMGMT | HQ | 99 | Device management | 12 |  |  |  |
| KAN-STAFF | KAN | 10 | Kandy staff | 50 |  |  |  |
| KAN-GUEST | KAN | 60 | Kandy guests | 25 |  |  |  |
| KAN-NETMGMT | KAN | 99 | Kandy device management | 6 |  |  |  |
| GAL-STAFF | GAL | 10 | Galle staff | 30 |  |  |  |
| GAL-GUEST | GAL | 60 | Galle guests | 12 |  |  |  |
| GAL-NETMGMT | GAL | 99 | Galle device management | 6 |  |  |  |

## WAN links (/30)

| Link | Your network (/30) | Side A address | Side B address |
|---|---|---|---|
| HQ-KAN |  |  |  |
| HQ-GAL |  |  |  |
| KAN-GAL |  |  |  |

## Loopbacks (/32)

Router loopbacks come from 10.10.1.224/27: R-HQ 10.10.1.224/32, R-KAN 10.10.1.225/32, R-GAL 10.10.1.226/32.
