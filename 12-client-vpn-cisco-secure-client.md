# 12 · Meraki Client VPN with Cisco Secure Client (AnyConnect)

Let remote users connect safely to the office network from anywhere, using Cisco Secure Client on Windows, macOS, iOS or Android.

## How it works
```
Remote laptop ──(Cisco Secure Client, HTTPS 443)──► MX ──► Office VLANs (servers, NVR, file shares)
```

Applies to: MX security appliance (firmware MX 16.16 or newer).

---

## ⚠️ Before you start
- Decide the VPN user range. It must **not overlap** any office VLAN or common home ranges. Example: `10.10.200.0/24`.
- Decide how users log in:
  - **Meraki Cloud Authentication**: users created in the Dashboard (simple)
  - **RADIUS / SAML**: users log in with their company accounts (larger setups)
- Port **TCP 443** on the MX public IP will be used by the VPN. Don't forward 443 to another device.

---

## Step 1: Get the MX hostname
**Security & SD-WAN → Monitor → Appliance status** → note the **hostname**, e.g.:
```
<your-network>-xxxx.dynamic-m.com
```
> This hostname always follows the MX public IP and comes with a trusted certificate, so users get no certificate warnings.

## Step 2: Turn on Cisco Secure Client VPN
**Security & SD-WAN → Configure → Client VPN → Cisco Secure Client settings**
| Setting | Value |
|---|---|
| Cisco Secure Client VPN | **Enabled** |
| Hostname | `<your-network>-xxxx.dynamic-m.com` |
| Port | `443` |
| Authentication type | **Meraki Cloud Authentication** (or RADIUS / SAML) |
| Client VPN subnet | `10.10.200.0/24` |
| DNS nameservers | Your internal DNS (or `Use Google Public DNS`) |
| Default route / tunneling | **Split tunnel**: only office networks go through the VPN (lighter); or **Full tunnel**: all traffic goes through the office (more control) |
| Split tunnel routes | `10.10.10.0/24`, `10.10.30.0/24` (the office VLANs users need) |

**Save**.

## Step 3: Create VPN users (Meraki Cloud Authentication)
**Network-wide → Configure → Users → Add new user**
| Field | Example |
|---|---|
| Name | `<User full name>` |
| Email (username) | `<user@your-domain>` |
| Password | `<Strong password>` |
| Authorized for | **Client VPN: Yes** |
| Expires | Never / a set date (contractors) |

**Create user**.

## Step 4: Limit what VPN users can reach (recommended)
**Network-wide → Configure → Group policies → Add a group** → `VPN-Users`
- **Layer 3 firewall:** allow only the servers they need, deny the rest of `10.0.0.0/8`.

Apply it: **Client VPN → Cisco Secure Client settings → Group policy:** `VPN-Users`.

---

## Step 5: Install and connect (user side)
1. Download **Cisco Secure Client** (link on the **Client VPN** page, or the Apple / Google app store on mobile).
2. Open it, then type the server:
```
<your-network>-xxxx.dynamic-m.com
```
3. Click **Connect** → enter the username and password → **OK**.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Connect from home / `<your mobile>` hotspot | Status: **Connected** |
| 2 | `ipconfig` on the laptop | VPN IP `10.10.200.x` |
| 3 | Open an office server / NVR by its internal IP | ✅ Works |
| 4 | Try a server **not** allowed in `VPN-Users` | ❌ Blocked |
| 5 | **Security & SD-WAN → Monitor → Client VPN** (Clients list) | User shown as connected |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| "Connection attempt failed" | Wrong hostname / port 443 forwarded elsewhere | Use the dynamic-m.com hostname; remove the 443 port forward |
| Login rejected | User not authorized for Client VPN | Users → **Authorized for Client VPN: Yes** |
| Connected, but can't reach servers | Missing split-tunnel routes / blocked by group policy | Add the office subnets; check the `VPN-Users` rules |
| Can't reach servers from some homes | Home network uses the same range | Pick a VPN subnet / office ranges that don't clash |
| Certificate warning | Using the IP instead of the hostname | Always use the hostname |

---

## ✅ Result
- Secure remote access from any device and any location
- Users reach only what they need
- No admin ports exposed to the internet

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
