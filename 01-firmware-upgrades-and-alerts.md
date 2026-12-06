# 01 · Meraki Firmware Upgrades and Alerts

Keep every Meraki device on safe, up-to-date firmware, and get notified the moment something goes offline.

## Why
- **Firmware:** fixes security bugs and adds features. Unplanned upgrades during work hours cause short outages.
- **Alerts:** you know about a problem before users call you.

Applies to: MX (security appliance), MS (switches), MR (access points).

---

## ⚠️ Before you start
- Dashboard access with **Organization admin** or **Network admin** rights.
- Agree on a **maintenance window** (e.g. late night / weekend) with `<Your Company>`.
- Take note of the current firmware version for each device type.

---

## Part 1: Firmware upgrades

### 1.1 Check the current versions
**Organization → Firmware upgrades → Overview**

You'll see each device type, its current version, and whether an update is available.

### 1.2 Set the upgrade window (automatic upgrades)
**Network-wide → General → Firmware upgrades**
1. **Upgrade window:** choose a day and time outside work hours (e.g. `Friday 02:00`).
2. Set the time zone to `<Your Time Zone>`.
3. **Save**.

> Meraki schedules automatic upgrades inside this window only.

### 1.3 Upgrade manually (planned)
**Organization → Firmware upgrades → Schedule upgrades**
1. Choose the product type (Security appliance / Switch / Wireless).
2. Select **`<Your Network>`**.
3. Pick the target version:
   - **Stable**: recommended for production
   - **Beta**: only for testing
4. Choose **Upgrade now** or **schedule** for the maintenance window.
5. **Schedule / Update**.

> Upgrade one product type at a time, in this order: **MR → MS → MX**. If something goes wrong, you'll know which one caused it.

### 1.4 Roll back (if needed)
**Organization → Firmware upgrades → Upgrade history → Rollback**, available for a limited time after an upgrade.

---

## Part 2: Alerts

### 2.1 Set who receives alerts
**Network-wide → Configure → Alerts**
- **Default recipients:** `<your IT email>` (use a shared IT mailbox, not a personal one)

### 2.2 Turn on the important alerts
| Device | Alert | Recommended |
|---|---|---|
| Security appliance | Goes offline for more than | 5 minutes |
| Security appliance | Primary uplink (WAN) changes / failover | On |
| Security appliance | DHCP lease pool is exhausted | On |
| Security appliance | VPN connectivity changes | On |
| Switch | Goes offline for more than | 5 minutes |
| Switch | Port goes down (uplinks / servers only) | On |
| Wireless | AP goes offline for more than | 5 minutes |
| Wireless | Rogue AP detected | On |
| Network-wide | Configuration settings are changed | On |
| Network-wide | Firmware upgrade scheduled / completed | On |

Click **Save**.

### 2.3 Mobile alerts (optional)
Install the **Meraki mobile app** on `<your mobile>`, log in, and enable push notifications.

---

## Test
1. **Alerts:** unplug one AP for over 5 minutes → you get an "offline" email. Plug it back in → "back online" email.
2. **Firmware:** **Organization → Firmware upgrades → Upgrade history** shows the upgrade as **Completed**.
3. All devices show **green** in the Dashboard after the upgrade.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| No alert emails | Wrong recipient or spam folder | Check the recipients; allow `@meraki.com` |
| Too many alerts | Every port alert is enabled | Alert on uplink / server ports only |
| Upgrade happened during work hours | Upgrade window not set | Part 1.2 |
| Issue after an upgrade | New firmware bug | Roll back (Part 1.4) and report it to Meraki support |

---

## ✅ Result
- Firmware stays current, upgraded only in the maintenance window
- Instant alerts for outages, WAN failover and config changes
- Safe rollback path

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
