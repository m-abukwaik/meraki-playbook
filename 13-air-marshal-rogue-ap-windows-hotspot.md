# 13 · Meraki Air Marshal: "Rogue AP" Alert Caused by a Windows Mobile Hotspot

Air Marshal raised a **rogue AP** alert on the company network. There was no strange device in the ceiling: it was a **company laptop sharing its connection with Windows Mobile Hotspot**. This guide shows how to confirm it, find the laptop, stop it, and prevent it.

## Why it's flagged as "rogue"
Meraki classifies a wireless network as **Rogue** when it's **seen on your wired LAN**, not just nearby.
```mermaid
flowchart LR
    A[Laptop on company LAN / Wi-Fi] -- turns on --> B[Windows Mobile Hotspot<br/>new Wi-Fi network]
    B -- broadcasts --> C[Meraki APs hear it]
    A -- same device's MAC<br/>seen on the LAN --> D[Air Marshal: ROGUE]
    C --> D
```
A hotspot on a company laptop is a real risk: it creates an **unmanaged back door** into the network, outside your firewall rules, content filtering and guest isolation.

Applies to: Meraki MR access points (Air Marshal).

---

## Step 1: Read the alert
**Wireless → Monitor → Air Marshal**
| Column | What to look for |
|---|---|
| **SSID** | Often a laptop name, e.g. `DESKTOP-XXXX 1234` or `<Username>'s laptop` |
| **Classification** | **Rogue** (seen on LAN), not just *Other* (neighbor) |
| **BSSID** | The hotspot's wireless MAC |
| **Seen by** | Which APs hear it, and signal strength |
| **Wired MAC / LAN** | The MAC seen on your wired network |

> Default Windows hotspot names look like `DESKTOP-ABC123 4567`. That's a strong hint.

## Step 2: Find the device
1. Copy the **wired MAC** (or the BSSID) from Air Marshal.
2. **Network-wide → Monitor → Clients** → search the MAC.
   - The hotspot BSSID is often **very close** to the laptop's real Wi-Fi MAC (differs in one or two characters). Search the first part of the MAC if there's no exact match.
3. The client page shows: **device name, user (if known), IP, switch port / AP, last seen**.
4. No match? Use the AP with the **strongest signal** (Seen by) to narrow down the physical area.

## Step 3: Stop it
1. Contact the user, or reach the laptop remotely.
2. On the laptop: **Settings → Network & Internet → Mobile hotspot → Off**.
3. Watch Air Marshal: the SSID disappears / stops being "seen on LAN".

> Explain **why** to the user: "It creates a door into the network that bypasses security." Most users turn it on just to share internet with their phone.

---

## Step 4: Prevent it
### Option A: Intune (Windows devices)
**Intune → Devices → Configuration → Create → Settings catalog**
- Search **Wi-Fi** → **Allow Internet Sharing** → **Block**
- Assign to all company Windows devices

### Option B: Group Policy (domain-joined)
**Computer Configuration → Administrative Templates → Network → Network Connections**
- **Prohibit use of Internet Connection Sharing on your DNS domain network** → **Enabled**

### Option C: Policy + awareness
Add to the acceptable use policy: *"Personal hotspots on company devices are not allowed."*

---

## Step 5: Tune Air Marshal
**Wireless → Configure → Air Marshal**
| Setting | Recommendation |
|---|---|
| **Allowlist** | Add known legitimate SSIDs (e.g. a vendor's approved network) |
| **Blocklist** | SSIDs that should never be allowed |
| **Rogue containment** | Use **with care**: containment actively disrupts the other network and may be **restricted by local regulations**. Prefer finding and removing the device. |

**Network-wide → Configure → Alerts**
- ✅ **A rogue AP is detected**: emailed to IT

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Turn on Mobile Hotspot on a test laptop connected to the LAN | Within minutes, Air Marshal shows it as **Rogue** + alert email |
| 2 | Turn it off | It stops being seen on the LAN |
| 3 | After the Intune / GPO policy applies | The hotspot option is **blocked / greyed out** |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Alert, but no matching client found | Hotspot MAC differs from the device MAC | Search a partial MAC; use the strongest AP to locate it |
| Classified "Other", not "Rogue" | Not seen on the wired LAN (neighbor network) | Usually harmless; monitor |
| Hotspot still possible after policy | Policy not applied / device not managed | Check the device check-in and Intune assignment |
| Repeated alerts from the same user | Habit / business need | Talk to the user; provide a proper solution (e.g. guest Wi-Fi for their phone) |

---

## ✅ Result
- Rogue AP explained and removed
- The laptop and user identified quickly
- Hotspots blocked on company devices
- Instant alerts if it happens again

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
