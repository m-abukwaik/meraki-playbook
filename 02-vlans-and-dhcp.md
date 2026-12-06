# 02 · Meraki VLANs and DHCP

Split one network into separate VLANs (staff, guests, cameras, management), each with its own IP range and automatic IPs from the MX.

## Example used in this guide
| VLAN ID | Name | Subnet | MX IP (gateway) |
|---|---|---|---|
| 1 | Management | `10.10.1.0/24` | `10.10.1.1` |
| 10 | Staff | `10.10.10.0/24` | `10.10.10.1` |
| 20 | Guest | `10.10.20.0/24` | `10.10.20.1` |
| 30 | Cameras | `10.10.30.0/24` | `10.10.30.1` |

Replace them with `<Your VLANs>` and `<Your IP ranges>`.

Applies to: MX security appliance + MS switches.

---

## ⚠️ Before you start
- Plan your VLANs and subnets on paper first. They must **not overlap** with other sites or VPN networks.
- Keep **VLAN 1** for Meraki device management (switches, APs).
- Changes apply to live traffic. Do them in a maintenance window.

---

## Part 1: Create the VLANs on the MX

### 1.1 Enable VLANs
**Security & SD-WAN → Configure → Addressing & VLANs**
- **Routing → Mode:** `VLANs`

### 1.2 Add each VLAN
Click **Add VLAN** and fill in:
| Field | Example (Staff) |
|---|---|
| Name | `Staff` |
| Subnet | `10.10.10.0/24` |
| MX IP | `10.10.10.1` |
| VLAN ID | `10` |

Repeat for each VLAN, then **Save**.

### 1.3 Set the MX LAN ports
Under **Per-port VLAN settings** on the same page:
| MX port | Type | Native VLAN | Allowed VLANs |
|---|---|---|---|
| Port to the switch | **Trunk** | `1` | `all` |
| Unused ports | **Disabled** | | |

**Save**.

---

## Part 2: DHCP for each VLAN

**Security & SD-WAN → Configure → DHCP**

For each VLAN:
| Setting | Recommended |
|---|---|
| Client addressing | **Run a DHCP server** |
| Lease time | `1 day` (staff) / `1 hour` (guests) |
| DNS nameservers | `Proxy to upstream DNS`, or custom (e.g. `8.8.8.8`, `1.1.1.1`) |
| Reserved IP ranges | e.g. `10.10.10.1 – 10.10.10.20` (for printers, servers, static devices) |
| Fixed IP assignments | Add `<your printer / server MAC>` → a fixed IP |

**Save**.

> Reserve a small range in each VLAN for devices with static IPs, so DHCP never gives those addresses out.

---

## Part 3: Carry the VLANs through the switch
**Switching → Configure → Switch ports**
| Port | Type | VLAN / Native | Allowed VLANs |
|---|---|---|---|
| Uplink to the MX | **Trunk** | Native `1` | `all` |
| Port to an AP | **Trunk** | Native `1` | `1,10,20` |
| PC / staff desk | **Access** | `10` | |
| Camera | **Access** | `30` | |

Details in [03 · Switch Ports](03-switch-ports-access-trunk-poe.md).

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Plug a PC into a VLAN 10 access port → `ipconfig` | IP `10.10.10.x`, gateway `10.10.10.1` |
| 2 | Plug a PC into a VLAN 30 port | IP `10.10.30.x` |
| 3 | Browse from each VLAN | Internet works |
| 4 | **Security & SD-WAN → DHCP** (Monitor → DHCP) | Leases shown per VLAN |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| PC gets `169.254.x.x` | VLAN not allowed on the trunk | Add the VLAN to the switch uplink and MX port |
| PC gets an IP from the wrong VLAN | Wrong access VLAN on the switch port | Fix the port's VLAN |
| Switch / AP goes offline after the change | Native VLAN changed on the uplink | Keep native VLAN `1` on uplinks |
| "Subnet overlaps" error | Same range used elsewhere (VPN, other site) | Choose a unique subnet |

---

## ✅ Result
- Separate VLANs for each group of devices
- Automatic IPs per VLAN, with reserved and fixed IPs for key devices
- VLANs carried from the MX through the switches

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
