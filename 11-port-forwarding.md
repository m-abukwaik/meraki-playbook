# 11 · Meraki MX Port Forwarding

Reach internal devices (NVR, server, switch web page, attendance device) from outside through the MX public IP, each on its own port and only from trusted IPs.

## Example used in this guide
| From outside | Goes to | Device |
|---|---|---|
| `<public IP>:8081` | `10.10.30.10:443` | NVR / cameras |
| `<public IP>:8082` | `10.10.10.20:443` | Internal web server |
| `<public IP>:3389` ❌ | | **Never** forward RDP. Use Client VPN (guide 12) |

Applies to: MX security appliance.

---

## ⚠️ Before you start
- The internal device needs a **fixed IP** (DHCP fixed assignment or static), see [02 · VLANs and DHCP](02-vlans-and-dhcp.md).
- Its **default gateway must be the MX** (e.g. `10.10.30.1`).
- Know the **trusted public IPs** that should be allowed (e.g. `<your head office IP>`).
- Prefer **HTTPS** ports on the device. Plain HTTP sends passwords unencrypted.

> Port forwarding opens a door from the internet. For admin access to many devices, **Client VPN** (guide 12) is safer.

---

## Step 1: Add the forwarding rule
**Security & SD-WAN → Configure → Firewall → Forwarding rules → Port forwarding → Add a port forwarding rule**
| Field | Example (NVR) |
|---|---|
| Description | `NVR remote view` |
| Uplink | `Internet 1` (or **Both**) |
| Protocol | `TCP` |
| Public port | `8081` |
| LAN IP | `10.10.30.10` |
| Local port | `443` |
| Allowed remote IPs | `<your trusted public IP>` (**never leave it as "Any"** unless truly needed) |

Repeat for each device (8082, 8083, …), then **Save**.

---

## Step 2 (optional): Other NAT types
| Type | Use when | Where |
|---|---|---|
| **1:1 NAT** | You have **extra public IPs** and one device should own one | Forwarding rules → 1:1 NAT |
| **1:Many NAT** | One extra public IP, forwarded to several devices by port | Forwarding rules → 1:Many NAT |

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | From a trusted IP, open `https://<public IP>:8081` | NVR login page loads |
| 2 | From an untrusted connection (`<your mobile>` data) | ❌ Doesn't load |
| 3 | **Security & SD-WAN → Monitor → Event log** | Shows the allowed / blocked attempts |

> You can find your public IP in **Security & SD-WAN → Appliance status → Uplink**.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Page doesn't load from outside | Device gateway isn't the MX | Set the device gateway to the MX VLAN IP |
| Works from one IP only | That's "Allowed remote IPs" doing its job | Add the other trusted IPs |
| Works on WAN 1, not WAN 2 | Rule set to Internet 1 only | Set Uplink to **Both** |
| Page loads from outside, not from inside the LAN | Hairpin access not supported | Use the device's local IP when inside |
| ISP blocks the port | Some ISPs block common ports (80, 443…) | Use a high public port (e.g. 8081+) |

---

## ✅ Result
- Each internal device reachable from outside on its own port
- Only trusted IPs can connect
- RDP and admin access kept behind the VPN

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
