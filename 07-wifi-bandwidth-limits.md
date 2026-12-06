# 07 · Meraki Wi-Fi Bandwidth Limits

Stop a few Wi-Fi users from using up all the internet. Set limits per SSID, per user, and per app type, with exceptions for VIP devices.

## Three levels of control
| Level | What it limits | Example |
|---|---|---|
| **Per SSID** | Total speed of one Wi-Fi network | Guest Wi-Fi max 30 Mbps |
| **Per client** | Each device on the SSID | Each guest max 5 Mbps |
| **Per app (shaping rules)** | Types of traffic | Video streaming max 2 Mbps per device |

Applies to: MR access points.

---

## ⚠️ Before you start
- Know your real internet speed, so the limits make sense.
- Decide which devices must **never** be limited (e.g. `<your manager laptop>`, meeting-room PC).

---

## Step 1: Open the settings
**Wireless → Configure → Firewall & traffic shaping** → select the SSID (e.g. `<Your Company>-Guest`)

## Step 2: Per-SSID and per-client limits
| Setting | Example (guest) | Example (staff) |
|---|---|---|
| Per-SSID bandwidth limit | `30 Mbps` down / `10 Mbps` up | Unlimited |
| Per-client bandwidth limit | `5 Mbps` down / `2 Mbps` up | `20 Mbps` down / `5 Mbps` up |
| Speed burst | **Enabled** | **Enabled** |

> **Speed burst** lets a device go faster for a few seconds (e.g. opening a page), then returns it to the limit. Browsing feels fast and the limit still holds.

## Step 3: Per-app limits (traffic shaping rules)
Same page → **Traffic shaping rules** → **Shape traffic: Enabled** → **Add a new rule**
| Rule | Definition (category) | Per-client limit |
|---|---|---|
| 1 | Video & music (streaming) | `2 Mbps` |
| 2 | Software updates | `1 Mbps` |
| 3 | File sharing / peer-to-peer | `512 Kbps` |

Optional on staff Wi-Fi: set **Priority: High** for `VoIP & video conferencing`, so calls stay clear.

**Save changes**.

---

## Step 4: Exceptions for VIP devices (group policy)

### 4.1 Create the policy
**Network-wide → Configure → Group policies → Add a group**
| Setting | Value |
|---|---|
| Name | `No-Limit` |
| Bandwidth | **Unlimited** (ignore SSID limits) |
| Traffic shaping | **Ignore SSID rules** |

**Save**.

### 4.2 Apply it to a device
**Network-wide → Monitor → Clients** → open `<your VIP device>` → **Policy:** `No-Limit` → **Save**.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Speed test on a guest device | ≈ 5 Mbps (short burst higher) |
| 2 | Two guest devices testing at once | Each ≈ 5 Mbps; SSID total ≤ 30 Mbps |
| 3 | Stream video on a guest device | Limited to ~2 Mbps (lower quality) |
| 4 | Speed test on the VIP device | Full speed |
| 5 | **Wireless → Monitor → Clients → device → Usage** | Matches the limits |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Limits not applied | Changes saved on the wrong SSID | Check the SSID selected at the top of the page |
| VIP device still limited | Group policy not set on that client | Step 4.2; check the client's policy |
| Browsing feels slow | Speed burst off / limit too low | Enable speed burst; raise the per-client limit |
| Calls choppy | Calls share bandwidth with downloads | Set VoIP priority **High** |

---

## ✅ Result
- No single user or SSID can take all the bandwidth
- Streaming, updates and P2P are kept under control
- VIP devices get full speed

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
