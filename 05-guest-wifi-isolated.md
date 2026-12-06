# 05 · Meraki Guest Wi-Fi (Isolated)

Give visitors internet access without letting them see your company network or each other.

## What "isolated" means here
- ❌ Guests can't reach company PCs, servers, printers or cameras
- ❌ Guests can't see each other's devices
- ✅ Guests get internet only

## Example used in this guide
| Item | Value |
|---|---|
| Wi-Fi name (SSID) | `<Your Company>-Guest` |
| Guest VLAN (Option B) | `20` |

Applies to: MR access points (+ MX for Option B).

---

## ⚠️ Before you start
- Decide on the method:
  - **Option A: NAT mode.** The simplest; the APs give guests their own IPs. Best for most offices.
  - **Option B: Guest VLAN.** Guests use a VLAN from the MX. Best if you need guest reports or rules on the MX.

---

## Step 1: Enable and name the SSID
**Wireless → Configure → SSIDs**
1. Pick an unused SSID → **Enabled**.
2. **Rename** → `<Your Company>-Guest`.
3. **Save**.

## Step 2: Security
**Wireless → Configure → Access control** → select `<Your Company>-Guest`
| Setting | Value |
|---|---|
| Association requirements | **Password** (`<Your guest password>`, changed regularly), or **Open** + splash page (see [06 · Splash Page](06-splash-login-page.md)) |
| WPA encryption mode | WPA2 and WPA3 (transition) |

## Step 3: Isolate the guests

### Option A: NAT mode (simplest)
Same page → **Client IP and VLAN**:
| Setting | Value |
|---|---|
| Client IP assignment | **Meraki AP assigned (NAT mode)** |

> In NAT mode, guests get IPs from the AP (`10.x.x.x`) and are **automatically blocked** from the LAN.

### Option B: Guest VLAN
Same page → **Client IP and VLAN**:
| Setting | Value |
|---|---|
| Client IP assignment | **Bridge mode** |
| VLAN tagging | VLAN `20` (Guest) |
| Layer 2 isolation | **Enabled**, so guests can't see each other |

Then block the company network:
**Wireless → Configure → Firewall & traffic shaping** → select `<Your Company>-Guest`
| Policy | Destination | Rule |
|---|---|---|
| **Deny** | **Local LAN** | Blocks all private networks |
| Allow | Any | Internet |

**Save changes**.

## Step 4: Limit guest speed (recommended)
Same page (**Firewall & traffic shaping**):
- **Per-client bandwidth limit:** e.g. `5 Mbps down / 2 Mbps up`
- **Per-SSID bandwidth limit:** e.g. `30 Mbps`

Details in [07 · Wi-Fi Bandwidth Limits](07-wifi-bandwidth-limits.md).

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Connect `<your mobile>` to `<Your Company>-Guest` | Connects; internet works |
| 2 | Ping a company PC / printer IP | ❌ No reply |
| 3 | Open a company server page | ❌ Doesn't load |
| 4 | Two guest phones: try to see each other (AirDrop / file share / ping) | ❌ Not visible |
| 5 | Speed test | Limited to the guest speed |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Guests can reach the company network | Bridge mode without the "Deny Local LAN" rule | Step 3, Option B firewall rule |
| Guests get no IP (Option B) | VLAN 20 not on the AP trunk / no DHCP | Allow VLAN 20; check DHCP on the MX |
| Guests can see each other | Layer 2 isolation off | Enable it (Option B) |
| Guest Wi-Fi slows down staff | No bandwidth limit | Step 4 |

---

## ✅ Result
- Visitors get internet only
- The company network is invisible to guests
- Guests can't see each other
- Guest traffic can't slow down staff

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
