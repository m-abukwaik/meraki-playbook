# 08 · Meraki MX Firewall Rules (Layer 3 and Layer 7)

Control traffic on the MX: which networks can talk to each other (Layer 3), and which apps or countries are blocked (Layer 7).

## Layer 3 vs Layer 7
| | Layer 3 | Layer 7 |
|---|---|---|
| Matches | IP, subnet, VLAN, port, protocol | Application, category, country |
| Example | "Guest VLAN can't reach Staff VLAN" | "Block peer-to-peer apps" |

Applies to: MX security appliance.

---

## ⚠️ Before you start
- VLANs are created (see [02 · VLANs and DHCP](02-vlans-and-dhcp.md)).
- Rules are read **top to bottom**, and the **first match wins**.
- The MX allows everything by default (`Allow Any Any` at the bottom).
- **Country blocking** needs the **Advanced Security** license.

---

## Part 1: Layer 3 rules (between networks)
**Security & SD-WAN → Configure → Firewall → Outbound rules → Add a rule**

### Example rules
| # | Policy | Protocol | Source | Destination | Dst port | Comment |
|---|---|---|---|---|---|---|
| 1 | **Allow** | TCP | `10.10.10.0/24` (Staff) | `10.10.30.10` (NVR) | `443` | Staff can view the cameras |
| 2 | **Deny** | Any | `10.10.20.0/24` (Guest) | `10.0.0.0/8` | Any | Guests can't reach internal networks |
| 3 | **Deny** | Any | `10.10.30.0/24` (Cameras) | Any | Any | Cameras have no internet / no other networks |
| 4 | **Allow** | Any | `10.10.30.0/24` (Cameras) | `10.10.30.10` (NVR) | Any | Cameras talk to the NVR only |
| — | Allow | Any | Any | Any | Any | *(default rule)* |

> **Order matters:** rule 4 must be **above** rule 3, or the cameras can't reach the NVR. Drag the rules to reorder them.

**Save**.

> Tip: use **VLAN names** in Source / Destination instead of typing subnets. They're easier to read.

---

## Part 2: Layer 7 rules (apps and countries)
Same page → **Layer 7 → Add a Layer 7 rule**
| # | Policy | Type | Value |
|---|---|---|---|
| 1 | Deny | Application category | **Peer-to-peer (P2P)** |
| 2 | Deny | Application category | **Gaming** |
| 3 | Deny | Application | `<App you want to block>` |
| 4 | Deny | Countries (traffic **to/from**) | `<Countries you don't do business with>` |

**Save**.

---

## Part 3: Protect the MX itself
Same page → **Security appliance services**:
| Service | Allowed remote IPs |
|---|---|
| ICMP ping | `None` (or your monitoring IP) |
| Web (local status page) | `None` |
| SNMP | `None` (unless needed) |

**Save**.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | From a guest device, ping a staff PC | ❌ Blocked |
| 2 | From a staff PC, open the NVR (`https://10.10.30.10`) | ✅ Works |
| 3 | From a camera, try the internet | ❌ Blocked |
| 4 | Open a P2P / game app | ❌ Blocked |
| 5 | **Security & SD-WAN → Monitor → Event log** | Shows the blocked attempts |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| A rule doesn't work | A rule above it matches first | Move it up |
| Everything blocked after a change | A broad `Deny Any` placed too high | Move it down / make it more specific |
| L7 block doesn't work on one app | App uses encrypted / changing traffic | Add an L3 rule for its servers, or use content filtering (guide 09) |
| No "Countries" option | Missing Advanced Security license | Upgrade the license |

---

## ✅ Result
- Each network can reach only what it needs
- Risky apps and categories blocked
- The MX itself hidden from the internet

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
