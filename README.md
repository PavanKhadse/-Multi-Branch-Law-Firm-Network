# Sterling & Cole Law Firm — CCNA Lab Documentation

> **Tool:** Cisco Packet Tracer | **Difficulty:** CCNA Upper Level

---

## Network Overview

Sterling & Cole Law Firm has three offices connected via serial WAN links:

- **Downtown HQ** — Lawyers, Paralegals, Reception, IT Admin
- **Uptown Branch** — Lawyers, Reception
- **Archive Site** — Case file server, IT monitoring PC

### Device Count (Lab Setup)

| Site | PCs / Devices | Switch | Router |
|---|---|---|---|
| Downtown HQ | 4 PCs | 1 × 2960 | 1 |
| Uptown Branch | 2 PCs | 1 × 2960 | 1 |
| Archive Site | 1 Server + 1 PC | 1 × 2960 | 1 |
| **Total** | **8 devices** | **3** | **3** |

---

## Task 1 — VLSM Subnetting

**Base network:** 10.10.10.0/24

### Subnet Table (sorted largest to smallest)

| # | Segment | Subnet | Mask | Usable Range | Broadcast | Gateway | Hosts |
|---|---|---|---|---|---|---|---|
| 1 | Downtown Lawyers | 10.10.10.0 | /27 | .1 – .30 | .31 | 10.10.10.1 | 30 |
| 2 | Downtown Paralegals | 10.10.10.32 | /27 | .33 – .62 | .63 | 10.10.10.33 | 30 |
| 3 | Uptown Lawyers | 10.10.10.64 | /27 | .65 – .94 | .95 | 10.10.10.65 | 30 |
| 4 | Downtown Reception | 10.10.10.96 | /28 | .97 – .110 | .111 | 10.10.10.97 | 14 |
| 5 | Uptown Reception | 10.10.10.112 | /28 | .113 – .126 | .127 | 10.10.10.113 | 14 |
| 6 | IT Admin | 10.10.10.128 | /29 | .129 – .134 | .135 | 10.10.10.129 | 6 |
| 7 | Archive | 10.10.10.136 | /29 | .137 – .142 | .143 | 10.10.10.137 | 6 |
| 8 | WAN Link 1 (DT↔UP) | 10.10.10.144 | /30 | .145 – .146 | .147 | — | 2 |
| 9 | WAN Link 2 (DT↔AR) | 10.10.10.148 | /30 | .149 – .150 | .151 | — | 2 |
| 10 | WAN Link 3 (UP↔AR) | 10.10.10.152 | /30 | .153 – .154 | .155 | — | 2 |

**Address space used:** 10.10.10.0 – 10.10.10.155
**Remaining free:** 10.10.10.156 – 10.10.10.255 (100 addresses)

---

## Task 2 — VLAN Configuration *(coming soon)*

## Task 3 — Inter-VLAN Routing *(coming soon)*

## Task 4 — Port Security *(coming soon)*

## Task 5 — OSPF *(coming soon)*

## Task 6 — Extended Named ACL *(coming soon)*

## Task 7 — Device Hardening *(coming soon)*

## Task 8 — SSHv2 & Remote Access *(coming soon)*

## Task 9 — Connectivity Audit *(coming soon)*
