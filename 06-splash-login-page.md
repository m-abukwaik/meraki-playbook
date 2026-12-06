# 06 · Meraki Splash / Login Page for Wi-Fi

Show a welcome page before guests get internet: accept the terms, or log in with a guest account that expires automatically.

## Two common options
| Option | Guest experience | Best for |
|---|---|---|
| **A. Click-through** | Sees a welcome page → taps **Continue** | Lobbies, waiting areas |
| **B. Sign-on (guest accounts)** | Enters a username and password you give them | Visitors, contractors, camps |

Applies to: MR access points.

---

## ⚠️ Before you start
- A guest SSID exists (see [05 · Guest Wi-Fi](05-guest-wifi-isolated.md)).
- Prepare `<Your Company>` logo (PNG) and a short terms-of-use text.

---

## Step 1: Turn on the splash page for the SSID
**Wireless → Configure → Access control** → select `<Your Company>-Guest`

**Splash page:**
- Option A → **Click-through**
- Option B → **Sign-on with Meraki Cloud Authentication**

**Save changes**.

## Step 2: Design the page
**Wireless → Configure → Splash page** → select `<Your Company>-Guest`
| Setting | Value |
|---|---|
| Logo | Upload `<Your Company>` logo |
| Message | `Welcome to <Your Company> Guest Wi-Fi. By continuing you accept the terms of use.` |
| Terms of use | Short rules (no illegal use, fair usage, etc.) |
| Where to go after | `<Your Company website>`, or the page the user originally wanted |
| Splash frequency | Every **1 day** (guests see it once a day) |

**Save changes**.

---

## Step 3 (Option B only): Create guest accounts
**Network-wide → Configure → Users** (Meraki Cloud Authentication users)
1. **Add new user**
2. Fill in:
| Field | Example |
|---|---|
| Name | `Guest-Visitor-01` |
| Email (username) | `guest01@<your-domain>` |
| Password | `<Generated password>` |
| Authorized for | `<Your Company>-Guest` SSID |
| Expires | e.g. **1 day** / **1 week** |
3. **Create user**. Share the username and password with the guest.

> Accounts stop working automatically when they expire. There's nothing to clean up.

---

## Step 4: Walled garden (optional)
**Wireless → Configure → Access control → Walled garden**

Add websites guests can open **before** logging in (e.g. `<Your Company website>`).

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Connect `<your mobile>` to the guest SSID | Splash page opens automatically |
| 2 | Option A: tap **Continue** | Internet works |
| 3 | Option B: log in with a guest account | Internet works |
| 4 | Option B: log in after the account expires | ❌ Rejected |
| 5 | **Wireless → Monitor → Clients** | Guest shows as **authorized** |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Splash page doesn't appear | Device cached an old session / browser uses HTTPS only | Open any `http://` site, or forget and reconnect to the Wi-Fi |
| Login works, no internet | Guest firewall too strict | Check the SSID firewall rules (guide 05) |
| Guest account rejected | Expired, or not authorized for this SSID | Check **Users → Authorized for / Expires** |
| Splash shows too often | Short splash frequency | Set it to 1 day |

---

## ✅ Result
- Professional welcome page with `<Your Company>` branding
- Guests accept the terms, or log in with temporary accounts
- Accounts expire automatically

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
