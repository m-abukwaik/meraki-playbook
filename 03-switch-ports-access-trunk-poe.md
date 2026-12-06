# 03 · Meraki Switch Ports: Access, Trunk and PoE

Configure Meraki switch ports correctly: access ports for end devices, trunk ports for uplinks and APs, and PoE for powered devices. Plus safe defaults that prevent loops.

## Port types in one line
| Type | Carries | Use for |
|---|---|---|
| **Access** | One VLAN | PCs, printers, cameras |
| **Trunk** | Many VLANs | Uplinks (switch ↔ MX / switch), access points |

Applies to: MS switches.

---

## ⚠️ Before you start
- VLANs already created (see [02 · VLANs and DHCP](02-vlans-and-dhcp.md)).
- Label your physical ports, or know which device is on which port.
- Never change the **uplink port** of the switch you're managing remotely unless you're sure. You can lose the switch.

---

## How to edit ports
**Switching → Configure → Switch ports**
1. Search or filter (e.g. `switch:<Your Switch Name>`).
2. Tick one or more ports → **Edit**.
3. Change the settings → **Update**.

> Select many ports at once to configure them in bulk.

---

## Part 1: Access port (PC / printer / camera)
| Setting | Value |
|---|---|
| Name | `<Device or desk name>` (e.g. `Desk-12`, `Printer-1F`) |
| Tags | `staff`, `camera`, etc. (makes filtering easy) |
| Port status | Enabled |
| Type | **Access** |
| VLAN | `10` (staff) / `30` (cameras) |
| Voice VLAN | Only if using IP phones (e.g. `40`) |
| STP guard | **BPDU guard** |
| PoE | Enabled only if the device needs power |

> **BPDU guard** shuts the port down if someone plugs in a switch or creates a loop. It stops one user from taking down the whole network.

---

## Part 2: Trunk port (uplink / access point)
| Setting | Uplink to MX or another switch | Port to an AP |
|---|---|---|
| Type | **Trunk** | **Trunk** |
| Native VLAN | `1` | `1` |
| Allowed VLANs | `all` | Only the Wi-Fi VLANs, e.g. `1,10,20` |
| STP guard | **Root guard** (on ports to downstream switches) / none on the uplink | Disabled |
| PoE | Off | **On** |

> Keep the native VLAN the same (`1`) on both ends of every trunk.

---

## Part 3: PoE (power for APs, cameras, phones)

### 3.1 Check the power budget
**Switching → Monitor → Switches → `<Your Switch>`**: check the PoE power used / available.

### 3.2 Turn PoE on or off per port
In port **Edit → PoE: Enabled / Disabled**.

### 3.3 Restart a stuck device (power cycle)
**Switching → Monitor → Switches → `<Your Switch>` → Tools → Cycle port**. Enter the port number. This restarts the AP or camera remotely without a site visit.

---

## Part 4: Good habits
- **Disable unused ports** (Port status: Disabled). No one can plug in a random device.
- **Name every port.** Troubleshooting becomes much faster.
- **Use tags** (`ap`, `camera`, `printer`, `uplink`) to find and bulk-edit ports in seconds.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | PC on an access port (VLAN 10) → `ipconfig` | IP from VLAN 10 |
| 2 | AP on a trunk + PoE port | AP powers up and comes online; SSIDs work on the right VLANs |
| 3 | Plug a small switch into an access port | Port blocked by BPDU guard (shows in port status) |
| 4 | **Tools → Cycle port** on the AP port | AP restarts and comes back online |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| AP has no power | PoE off or budget exhausted | Enable PoE; check the power budget |
| AP online, Wi-Fi clients get no IP | Wi-Fi VLAN not allowed on the AP trunk | Add the VLAN to allowed VLANs |
| Port shows "BPDU guard blocked" | A switch or loop was detected | Remove the device, then re-enable the port |
| Switch offline after editing | Uplink changed by mistake | Revert the change, or fix it locally on site |

---

## ✅ Result
- Clean, named, tagged ports
- Correct VLANs on access and trunk ports
- PoE managed and remotely restartable
- Loops and rogue switches blocked automatically

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
