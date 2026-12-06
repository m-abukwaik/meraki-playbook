# 00 · Meraki First Setup: Claim Devices and Create the Network

From boxes on the desk to a working Meraki network (MX security appliance, MS switches, MR access points) managed from the Dashboard.

## The plan
```
ISP ──► MX (Internet port) ──► MS switch ──► MR access points / PCs
                 │
          Meraki Dashboard (cloud)
```

---

## ⚠️ Before you start
- A Meraki Dashboard account (dashboard.meraki.com)
- The **order number** or the **serial numbers** (on each device's sticker)
- Valid **licenses** for every device
- ISP details: **DHCP**, or **static IP** (IP, mask, gateway, DNS)
- Firewall at the site allows outbound to the Meraki cloud (TCP 443, UDP 7351)

---

## Step 1: Create the organization (first time only)
1. Go to **dashboard.meraki.com** → **Create an account**.
2. Enter the organization name (e.g. `<Your Company>`) and the first network name (e.g. `<Your Site>`).

## Step 2: Claim the devices
1. **Organization → Inventory → Claim**.
2. Enter the **order number** (claims everything at once) or each **serial number**.
3. Confirm the devices appear under **Unused**.

## Step 3: Add the license
1. **Organization → License info**.
2. Add the license key, then confirm the expiry date and the device count.

## Step 4: Create the network
1. **Organization → Create network**.
2. Name: `Site-A`. Type: **Combined hardware**.
3. Select the claimed devices → **Create network**.

## Step 5: Name each device
**Security & SD-WAN / Switching / Wireless → Appliance / Switch / Access point status → Edit name**

Use clear names, e.g. `SITE-A-MX`, `SITE-A-SW-01`, `SITE-A-AP-LOBBY`.

---

## Step 6: Bring the MX online

### Option A: ISP gives IP automatically (DHCP)
1. Connect the ISP cable to the MX **Internet 1** port.
2. Power on. The MX gets an IP and contacts the cloud. The status LED turns **white/green** when connected.

### Option B: Static IP from the ISP
1. Connect a laptop to an MX **LAN** port.
2. Open:
```
http://setup.meraki.com
```
3. Log in: username = **device serial number**, password = blank (first time).
4. **Configure → Uplink → Internet 1 → Static**. Enter the IP, mask, gateway and DNS → **Save**.
5. Connect the ISP cable to **Internet 1**.

## Step 7: Bring the switch and APs online
1. MX **LAN** port → switch uplink port.
2. APs → **PoE** ports on the switch (or use PoE injectors).
3. Switches and APs get an IP from the MX and come online in the Dashboard automatically.

---

## Step 8: Test
| # | Check | Where | Expected |
|---|---|---|---|
| 1 | MX online | Security & SD-WAN → Appliance status | Green, public IP shown |
| 2 | Switch online | Switching → Switches | Green |
| 3 | APs online | Wireless → Access points | Green |
| 4 | Laptop on switch | `ipconfig` | IP from the MX, internet works |
| 5 | Ping from the cloud | Appliance status → Tools → Ping `8.8.8.8` | Replies |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| MX not coming online | Wrong uplink settings / ISP blocks | Check `setup.meraki.com` → Uplink; confirm TCP 443 / UDP 7351 out |
| Device stays "Never connected" | Not claimed / not in the network | Check Inventory and add it to the network |
| AP has no power | Switch port not PoE / PoE budget full | Use a PoE port; check Switching → port → PoE |
| Devices online, no internet for users | Missing DHCP / VLAN setup | See [02 · VLANs and DHCP](02-vlans-and-dhcp.md) |

---

## ✅ Result
- All devices claimed, licensed and named
- MX, switches and APs online in one network
- Users get internet

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
