# 10 · Meraki MX Traffic Shaping

Control internet bandwidth for the whole site (wired + Wi-Fi): limit heavy apps, prioritize business apps and calls, and set a fair limit per device.

> Wi-Fi only? See [07 · Wi-Fi Bandwidth Limits](07-wifi-bandwidth-limits.md). This guide covers **all traffic through the MX**.

Applies to: MX security appliance.

---

## ⚠️ Before you start
- Know the **real speed** of each internet line (run a speed test from the MX: **Appliance status → Tools**).
- Decide which apps are **business-critical** (e.g. Microsoft 365, Teams, `<your ERP>`) and which are **low priority** (streaming, updates).

---

## Step 1: Tell the MX your internet speed
**Security & SD-WAN → Configure → SD-WAN & traffic shaping → Uplink configuration**
| Uplink | Download | Upload |
|---|---|---|
| WAN 1 | `<your WAN1 speed>` (e.g. 100 Mbps) | `<e.g. 20 Mbps>` |
| WAN 2 | `<your WAN2 speed>` (if any) | `<…>` |

> Without the correct speeds, priorities can't work properly.

## Step 2: Uplink selection (two internet lines)
Same page → **Uplink selection**:
| Setting | Value |
|---|---|
| Global preference | Primary uplink **WAN 1** |
| Load balancing | **Enabled** (uses both lines) |
| Flow preferences (optional) | e.g. VoIP / video calls → **WAN 2** |

## Step 3: Per-device limit (fair use)
Same page → **Global bandwidth limits**:
| Setting | Example |
|---|---|
| Per-client limit | `20 Mbps` down / `5 Mbps` up |
| Speed burst | **Enabled** |

## Step 4: Traffic shaping rules
Same page → **Traffic shaping rules** → **Default rules: Enabled** → **Add a new rule**
| # | Definition (category / app) | Per-client limit | Priority |
|---|---|---|---|
| 1 | VoIP & video conferencing | Unlimited | **High** |
| 2 | `<Your business apps>` (e.g. Office 365) | Unlimited | **High** |
| 3 | Video & music streaming | `2 Mbps` | Low |
| 4 | Software updates | `2 Mbps` | Low |
| 5 | File sharing / peer-to-peer | `512 Kbps` | Low |

**Save**.

---

## Step 5: Exceptions (VIP or server devices)
**Network-wide → Configure → Group policies → Add a group**
| Setting | Value |
|---|---|
| Name | `Priority-Devices` |
| Bandwidth | **Unlimited** |
| Traffic shaping | **Ignore** network rules |

Apply it: **Network-wide → Monitor → Clients** → `<your device>` → **Policy:** `Priority-Devices`.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Speed test from a normal PC | ≈ per-client limit |
| 2 | Stream video while on a Teams call | The call stays clear; video quality drops |
| 3 | Speed test on a `Priority-Devices` device | Full speed |
| 4 | **Security & SD-WAN → Monitor → Traffic analytics** | Usage per app and category |
| 5 | Unplug WAN 1 (two-line sites) | Traffic moves to WAN 2 |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Calls still choppy | Uplink speeds not set / set too high | Step 1: enter the real speeds |
| Shaping rule not applied | App in a different category | Check **Traffic analytics** to see the real category |
| A device still limited | Group policy not applied | Step 5; check the client's policy |
| Only one WAN used | Load balancing off | Step 2 |

---

## ✅ Result
- Business apps and calls always come first
- Streaming, updates and P2P can't flood the line
- Fair speed per device, with VIP exceptions
- Both internet lines used smartly

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
