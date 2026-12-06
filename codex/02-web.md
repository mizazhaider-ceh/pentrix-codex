![h](https://capsule-render.vercel.app/api?type=soft&color=0:cb2d3e,100:ef473a&height=90&section=header&text=Web%20Exploitation&fontSize=34&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 02 of 10**

> 🦅 *"The web is where the money, the bugs, and the bounties live. Master this and you never go hungry."* — **MIHx01**

> ⚠️ Every payload here is standard security-education material. Fire it only at your own labs, [PortSwigger Academy](https://portswigger.net/web-security), or an authorized program.

```mermaid
flowchart TD
    I[User Input] -->|reaches a DB| SQLi
    I -->|reflected to browser| XSS
    I -->|server fetches a URL| SSRF
    I -->|object reference| IDOR
    I -->|into a template| SSTI
    I -->|as a file| Upload
```

---

## 🔱 Sub-skill 1 — SQL Injection

**📖 What it is:** user input reaches a SQL query unsanitized — you rewrite the query's logic, read the whole database, sometimes get RCE.

**🛠️ The Ways:**
```sql
' OR '1'='1' --                              -- auth bypass
' AND 1=1 --   vs   ' AND 1=2 --             -- boolean-blind confirmation
' UNION SELECT username,password FROM users --  -- extraction
```
```bash
sqlmap -u "https://t.com/item?id=1" --batch --dbs   -- confirm & automate
```

**📚 Resources:** [PortSwigger SQLi](https://portswigger.net/web-security/sql-injection) · [My pentrix-sqli](https://github.com/mizazhaider-ceh/pentrix-sqli)

**💡 MIHx01's Tips:** Test *every* parameter, not just `id`. Blind SQLi (time-based) is slow but real — `'; WAITFOR DELAY '0:0:5'--` that responds in 5s is a confession.
> 🦅 *"If the app talks to a database, the database will talk to you — just ask it nicely with a quote."*

---

## 🔱 Sub-skill 2 — Cross-Site Scripting (XSS)

**📖 What it is:** your JavaScript runs in someone else's browser. Context decides the payload.

**🛠️ The Ways:**
| Context | Payload |
| --- | --- |
| HTML body | `<script>alert(document.domain)</script>` |
| Attribute | `" autofocus onfocus=alert(1) x="` |
| JS string | `';alert(1);//` |

Three types: **Reflected** (same response), **Stored** (fires for other users — highest impact), **DOM** (client-side sink, invisible in HTTP — you must read the JS).

**📚 Resources:** [PortSwigger XSS](https://portswigger.net/web-security/cross-site-scripting) · [Google XSS Game](https://xss-game.appspot.com/) · [My pentrix-xss](https://github.com/mizazhaider-ceh/pentrix-xss) · [XSS-Hunter](https://github.com/mizazhaider-ceh/XSS-Hunter)

**💡 MIHx01's Tips:** `alert(1)` proves reflection; `alert(document.domain)` proves *where* it fires — report the second. Stored > reflected every time for severity.
> 🦅 *"XSS is you whispering JavaScript into a stranger's browser. Whisper responsibly."*

---

## 🔱 Sub-skill 3 — SSRF (Server-Side Request Forgery)

**📖 What it is:** you make the *server* fetch a URL you control — pivoting into its internal network and cloud metadata.

**🛠️ The Ways:**
```
http://169.254.169.254/latest/meta-data/iam/security-credentials/   # cloud creds
http://2130706433/    http://[::1]    http://localhost.             # localhost bypasses
```

**📚 Resources:** [PortSwigger SSRF](https://portswigger.net/web-security/ssrf) · [flAWS.cloud](http://flaws.cloud/) (what SSRF→metadata really leads to)

**💡 MIHx01's Tips:** For blind SSRF, point it at a callback listener (interactsh) — if your server gets a ping, it's confirmed, even with no response in-band.
> 🦅 *"SSRF turns the server into your confused little errand boy. Send it somewhere it shouldn't go."*

---

## 🔱 Sub-skill 4 — IDOR / BOLA

**📖 What it is:** the server checks you're logged in, but not that the object is *yours*. Change the ID, read someone else's data.

**🛠️ The Ways:** `GET /api/orders/1042` → change to `1043`. Test **horizontal** (other users' data) and **vertical** (admin functions from a normal account). Look for sequential IDs, predictable UUIDs, IDs in hidden fields/cookies.

**📚 Resources:** [PortSwigger Access Control](https://portswigger.net/web-security/access-control) · [OWASP crAPI](https://owasp.org/projects/crapi/)

**💡 MIHx01's Tips:** The #1 bug-bounty earner, because scanners can't understand "whose object is this." Two accounts side by side is your best weapon here.
> 🦅 *"The server trusts your login. It forgot to ask if the data was yours. Rude of it, really."*

---

## 🔱 Sub-skill 5 — Authentication & JWT

**📖 What it is:** breaking login, session, and token logic — the stuff that protects everything else.

**🛠️ The Ways:** test for weak password policy, username enumeration, broken password reset, and JWT flaws: `alg:none`, weak HMAC secrets, missing expiry, signature not verified.
```bash
# crack a weak JWT secret
hashcat -m 16500 token.jwt rockyou.txt
```

**📚 Resources:** [PortSwigger Auth](https://portswigger.net/web-security/authentication) · [My pentrix-jwt](https://github.com/mizazhaider-ceh/pentrix-jwt) · [Auth-Hunter](https://github.com/mizazhaider-ceh/Auth-Hunter)

**💡 MIHx01's Tips:** Always decode the JWT first (jwt.io) — half of them put `"role":"user"` right there, begging to be flipped to `admin`.
> 🦅 *"A JWT signed with `secret` is a diary with 'do not read' written on a glass cover."*

---

## 🔱 Sub-skill 6 — File Upload & SSTI

**📖 What it is:** two fast roads to RCE. Upload bypass (shell disguised as an image) and template injection (your input gets *evaluated*).

**🛠️ The Ways:**
- Upload: `shell.php.jpg`, content-type spoofing, polyglots
- SSTI test: send `{{7*7}}` — if the response says `49`, the template is executing your input → escalate to RCE

**📚 Resources:** [PortSwigger File Upload](https://portswigger.net/web-security/file-upload) · [PortSwigger SSTI](https://portswigger.net/web-security/server-side-template-injection) · [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)

**💡 MIHx01's Tips:** `{{7*7}}` returning `49` is the single most satisfying number in web hacking. Memorize the per-engine escalation from there.
> 🦅 *"If `7*7` comes back as `49`, you don't have a bug — you have a shell waiting to happen."*

---

## 🔱 Sub-skill 7 — API & GraphQL

**📖 What it is:** APIs break differently — object-level auth, mass assignment, and GraphQL's chatty introspection.

**🛠️ The Ways:**
```graphql
{ __schema { types { name fields { name } } } }   # introspection = the whole schema, free
```
Test BOLA (IDOR's API cousin), mass assignment (send `"isAdmin":true` in a profile update), and batching to bypass rate limits.

**📚 Resources:** [OWASP API Top 10](https://owasp.org/www-project-api-security/) · [OWASP crAPI](https://owasp.org/projects/crapi/)

**💡 MIHx01's Tips:** Always try introspection first. A prod API with it enabled just handed you the blueprints.
> 🦅 *"REST hides its secrets. GraphQL will cheerfully describe its own, if you ask with `__schema`."*

---

[🦅 ← Codex Home](../README.md) · [Next: Network & AD →](03-network-ad.md)

> 🦅 *"The web isn't broken. It's just... very trusting. Use that gently."* — **MIHx01**
