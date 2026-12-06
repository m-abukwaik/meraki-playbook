# 04 · Meraki Staff Wi-Fi (SSID)

Create a secure Wi-Fi network for staff, placed on the staff VLAN, with good performance settings.

## Example used in this guide
| Item | Value |
|---|---|
| Wi-Fi name (SSID) | `<Your Company>-Staff` |
| Security | WPA2/WPA3 with a password (or 802.1X, see below) |
| VLAN | `10` (Staff) |

Applies to: MR access points.

---

## ⚠️ Before you start
- The staff VLAN exists and has DHCP (see [02 · VLANs and DHCP](02-vlans-and-dhcp.md)).
- AP switch ports are **trunks** that allow the staff VLAN (see [03 · Switch Ports](03-switch-ports-access-trunk-poe.md)).

---

## Step 1: Enable and name the SSID
**Wireless → Configure → SSIDs**
1. Pick an unused SSID → **Enabled**.
2. **Rename** → `<Your Company>-Staff`.
3. **Save**.

## Step 2: Security
**Wireless → Configure → Access control** → select `<Your Company>-Staff`

### Option A: Password (small / medium offices)
| Setting | Value |
|---|---|
| Association requirements | **Password (Pre-shared key)** |
| Password | `<Your strong Wi-Fi password>` (12+ characters) |
| WPA encryption mode | **WPA2 and WPA3 (transition)**, or **WPA3 only** if all devices support it |

### Option B: Company accounts (larger offices)
| Setting | Value |
|---|---|
| Association requirements | **Enterprise with** `Meraki Cloud Authentication` or `my RADIUS server` |
> Users log in with their own username and password, so there's no shared password to leak.

## Step 3: Put clients on the staff VLAN
Same page → **Client IP and VLAN**:
| Setting | Value |
|---|---|
| Client IP assignment | **Bridge mode** (make clients part of the LAN) |
| VLAN tagging | **Use VLAN tagging** → VLAN `10` |

## Step 4: Performance settings
Same page → **Wireless options**:
| Setting | Value | Why |
|---|---|---|
| Band selection | **Dual band with band steering** | Pushes capable devices to 5 GHz (faster) |
| Minimum bitrate | `12 Mbps` | Stops slow, far-away clients from slowing everyone |
| 802.11r (Fast roaming) | Enabled (if devices support it) | Smooth roaming between APs |
| Splash page | **None** | Staff don't need a login page |

**Save changes**.

## Step 5: Radio settings (optional, recommended)
**Wireless → Configure → Radio settings**
- Leave **Auto channel** and **Auto power** on (Meraki AutoRF).
- 5 GHz channel width: **40 MHz** in busy offices, **80 MHz** in quiet ones.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Connect a laptop / `<your mobile>` to `<Your Company>-Staff` | Connects with the password |
| 2 | `ipconfig` / Wi-Fi details | IP from VLAN 10 (e.g. `10.10.10.x`) |
| 3 | Browse | Internet works |
| 4 | **Wireless → Monitor → Clients** | Device listed on the staff SSID, 5 GHz |
| 5 | Walk between APs on a call | No drop |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Connects, but no IP | VLAN not allowed on the AP trunk | Allow VLAN 10 on the AP switch port |
| Old devices can't connect | WPA3 only | Use WPA2/WPA3 transition mode |
| Slow Wi-Fi | Clients stuck on 2.4 GHz / low bitrate | Band steering + minimum bitrate 12 |
| SSID not visible | SSID disabled, or not broadcast on that AP | Check SSID enabled + availability tags |

---

## ✅ Result
- Secure staff Wi-Fi on its own VLAN
- Fast 5 GHz connections with smooth roaming
- No shared-password risk (with the Enterprise option)

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
