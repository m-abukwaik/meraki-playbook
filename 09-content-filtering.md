# 09 · Meraki Content Filtering

Block unwanted website categories (adult, gambling, malware…), enforce SafeSearch, and allow exceptions, with different rules for staff and guests.

Applies to: MX security appliance. Requires the **Advanced Security** license.

---

## ⚠️ Before you start
- Agree on the blocked categories with `<Your Company>` management / HR policy.
- Content filtering works on **HTTPS** sites by domain name. Users see a block page (or a browser error on some HTTPS sites).
- Filtering applies to traffic that passes **through the MX**.

---

## Part 1: Block categories (everyone)
**Security & SD-WAN → Configure → Content filtering**

**Category blocking → Content categories**: add:
| Category | Why |
|---|---|
| Adult / Pornography | Policy |
| Gambling | Policy |
| Illegal content / Hacking | Security |
| Malware / Phishing sites | Security |
| Proxy avoidance / Anonymizers | Stops users bypassing the filter |
| Peer-to-peer | Bandwidth / legal risk |

**Threat categories** (if listed): add **all** malware and phishing threat categories.

**URL category list size:** **Full list** (more accurate).

## Part 2: SafeSearch
Same page:
| Setting | Value |
|---|---|
| Web search filtering | **Enabled** (forces SafeSearch on Google / Bing) |
| Restricted YouTube content | **Enabled** (YouTube restricted mode) |

## Part 3: Custom block and allow lists
Same page:
| List | Example |
|---|---|
| **Blocked URL patterns** | `<site-you-want-to-block.com>` |
| **Allowed URL patterns** | `<business-site-wrongly-blocked.com>` |

> Allowed URLs **win** over blocked categories. Use this list to fix false blocks.

**Save**.

---

## Part 4: Different rules for guests (group policy)

### 4.1 Create a stricter policy
**Network-wide → Configure → Group policies → Add a group**
| Setting | Value |
|---|---|
| Name | `Guest-Filtering` |
| Content filtering | **Append** to network rules |
| Extra blocked categories | e.g. Social networking, Streaming media, Online gaming |

**Save**.

### 4.2 Apply it to the guest VLAN
**Security & SD-WAN → Configure → Addressing & VLANs** → edit the **Guest** VLAN → **Group policy:** `Guest-Filtering` → **Save**.

> Every device in the guest VLAN now follows the stricter rules automatically.

---

## Test
| # | Test | Expected |
|---|---|---|
| 1 | Open a known adult / gambling site | ❌ Meraki block page |
| 2 | Search on Google | SafeSearch locked **on** |
| 3 | Open a site in the allowed list | ✅ Loads |
| 4 | From the guest VLAN, open a social network | ❌ Blocked |
| 5 | From staff, open the same social network | ✅ Loads (unless blocked for everyone) |
| 6 | **Security & SD-WAN → Monitor → Security center** | Shows blocked events |

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Site not blocked | Cached DNS / browser session | Clear the browser cache; try a private window |
| Business site blocked | Wrong category | Add it to **Allowed URL patterns** |
| Users bypass with a VPN app | VPN apps not blocked | Block "Proxy avoidance" + VPN apps in L7 (guide 08) |
| Guest rules apply to staff | Policy set on the wrong VLAN | Check the VLAN group policy |
| Option missing | No Advanced Security license | Upgrade the license |

---

## ✅ Result
- Harmful and unwanted sites blocked
- SafeSearch enforced
- Stricter rules for guests, normal rules for staff
- Easy exceptions for business sites

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
