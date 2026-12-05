# Stage 1: test results

Run each test from the device in the "From" column (Desktop, then Command Prompt, then `ping <address>`).
The first ping can time out while the computer learns the other address (ARP), so run it twice.
A test **passes** when the result matches the "Expected" column. "Blocked" is a pass when the ping fails.

| # | From | To | Address | Expected | Why | Result (Pass or Fail) |
|---|---|---|---|---|---|---|
| 1 | PC-SALES | its gateway (R-HQ) | 10.10.0.1 | Works | Same VLAN as the router sub-interface. |  |
| 2 | PC-SALES | PC-IT | 10.10.1.34 | Works | Routing between VLANs at HQ. |  |
| 3 | PC-SALES | SRV-HQ | 10.10.1.146 | Works | Staff can use the server. |  |
| 4 | PC-SALES | PC-FIN | 10.10.1.2 | Blocked | R4: ACL SALES-IN blocks Sales from Finance. |  |
| 5 | PC-FIN | PC-SALES | 10.10.0.2 | Blocked | ACLs do not remember connections. The reply from Sales is blocked, so the ping fails. |  |
| 6 | PC-IT | PC-FIN | 10.10.1.2 | Works | Only Sales is blocked from Finance. |  |
| 7 | PC-KAN-STAFF | SRV-HQ | 10.10.1.146 | Works | Kandy to HQ over the WAN. |  |
| 8 | PC-KAN-STAFF | PC-GAL-STAFF | 10.10.1.98 | Works | Branch to branch. |  |
| 9 | PC-GAL-STAFF | SRV-HQ | 10.10.1.146 | Works | Galle to HQ over the WAN. |  |
| 10 | PC-GUEST-HQ | SRV-HQ | 10.10.1.146 | Blocked | R3: ACL GUEST-IN blocks guests from internal networks. |  |
| 11 | PC-GUEST-HQ | PC-SALES | 10.10.0.2 | Blocked | R3. |  |
| 12 | PC-GUEST-HQ | its own gateway | 10.10.0.129 | Blocked | Also blocked for now, because the ACL denies every 10.x address. Stage 2 gives guests internet access. |  |
| 13 | PC-KAN-GUEST | PC-KAN-STAFF | 10.10.0.194 | Blocked | R3 at the Kandy branch. |  |
| 14 | PC-GAL-GUEST | SRV-HQ | 10.10.1.146 | Blocked | R3 at the Galle branch. |  |
| 15 | PC-IT | SW-HQ | 10.10.1.162 | Works | R5: IT can reach the switches. |  |
| 16 | PC-IT | SW-KAN | 10.10.1.194 | Works | R5, across the WAN. |  |
| 17 | PC-IT | SW-GAL | 10.10.1.202 | Works | R5, across the WAN. |  |
| 18 | PC-SALES | SW-HQ | 10.10.1.162 | Blocked | R5: ACL MGMT-OUT on R-HQ. |  |
| 19 | PC-KAN-STAFF | SW-KAN | 10.10.1.194 | Blocked | R5: ACL MGMT-OUT on R-KAN. |  |

## OSPF checks

- On **R-HQ**: `show ip ospf neighbor` shows 2 neighbours, both **FULL**. `show ip route ospf` shows **9** routes that start with `O`.
- On **R-KAN**: `show ip ospf neighbor` shows 2 neighbours, both **FULL**. `show ip route ospf` shows **13** routes that start with `O`.
- On **R-GAL**: `show ip ospf neighbor` shows 2 neighbours, both **FULL**. `show ip route ospf` shows **13** routes that start with `O`.

## Failover test

1. On PC-GAL-STAFF run `tracert 10.10.1.146`. Expected path: 10.10.1.97 → 10.10.1.213 → 10.10.1.146
2. On R-HQ: `configure terminal`, `interface gigabitEthernet 0/2`, `shutdown`. Wait about 40 seconds.
3. Run the same `tracert` again. Expected path: 10.10.1.97 → 10.10.1.217 → 10.10.1.209 → 10.10.1.146
4. On R-HQ: `no shutdown`. Wait about 40 seconds and run `tracert` again. The path should be the short one again.

What I saw: [write it here]
