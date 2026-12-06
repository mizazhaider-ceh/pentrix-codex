![h](https://capsule-render.vercel.app/api?type=soft&color=0:11998e,100:38ef7d&height=90&section=header&text=Reconnaissance%20%26%20OSINT&fontSize=32&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 01 of 10**

> 🦅 *"Amateurs attack. Pros recon first, then attack once. Recon is 80% of the kill — the trigger pull is the other 20%."* — **MIHx01**

Reconnaissance is mapping your target's **real** attack surface before you touch it. The hacker who maps more, wins more. This whole skill is about seeing what the target forgot it was showing the world.

```mermaid
flowchart LR
    A[Target] --> B[Passive Recon]
    A --> C[Active Recon]
    B --> D[OSINT]
    B --> E[Dorking]
    C --> F[Subdomains]
    C --> G[Fingerprinting]
    D & E & F & G --> H[(Attack Surface Map)]
```

---

## 🔱 Sub-skill 1 — Passive Recon

**📖 What it is:** gathering intel *without sending a single packet to the target* — so you leave no trace. Everything already public: DNS records, certificate logs, archived pages, leaked data.

**🛠️ The Ways:**
```bash
# certificate transparency logs leak every subdomain a cert was issued for
curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u

# the wayback machine remembers URLs the site deleted years ago
curl -s "http://web.archive.org/cdx/search/cdx?url=target.com/*&output=text&fl=original&collapse=urlkey"
```

**📚 Resources:**
- [crt.sh](https://crt.sh/) — certificate transparency search (free)
- [Wayback Machine](https://web.archive.org/) + [waybackurls](https://github.com/tomnomnom/waybackurls)
- [OSINT Framework](https://osintframework.com/) — the map of every OSINT tool

**💡 MIHx01's Tips:** Passive recon is free and silent — do *all* of it before you send one active packet. The forgotten `dev.`, `staging.`, `old.` subdomain is where the real bugs sleep.
> 🦅 *"The internet never forgets. crt.sh and Wayback are your time machine."*

---

## 🔱 Sub-skill 2 — OSINT (Open-Source Intelligence)

**📖 What it is:** building a picture of the people and infrastructure behind a target — emails, employees, tech stack, exposed devices.

**🛠️ The Ways:**
```bash
# harvest emails, subdomains, hosts from public sources
theHarvester -d target.com -b all

# Shodan: search the internet's devices, not its websites
# shodan search 'org:"Target Inc" port:3389'
```

**📚 Resources:**
- [theHarvester](https://github.com/laramies/theHarvester) · [Recon-ng](https://github.com/lanmaster53/recon-ng)
- [Shodan](https://www.shodan.io/) (free tier + API key) · [Censys](https://search.censys.io/)
- [My X-Recon](https://github.com/mizazhaider-ceh/X-Recon) · [Intel-Scan](https://github.com/mizazhaider-ceh/Intel-Scan)

**💡 MIHx01's Tips:** People are the softest target. One LinkedIn "we're hiring a Django dev" tells you the entire backend stack for free.
> 🦅 *"OSINT is just professional stalking with a scope document. Stay on the legal side of curious."*

---

## 🔱 Sub-skill 3 — Google & Search Dorking

**📖 What it is:** using advanced search operators to find exposed files, panels, and secrets the target never meant to index.

**🛠️ The Ways:**
```
site:target.com ext:env | ext:sql | ext:log      # exposed config/db/log files
site:target.com inurl:admin | inurl:login         # admin panels
intitle:"index of" site:target.com               # open directory listings
```
Pivot the same idea into Shodan (`product:`, `port:`), GitHub (leaked keys in code), and Censys dorks.

**📚 Resources:**
- [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database) — the canonical, live-updated dork list
- [cipher387/Dorks-collections-list](https://github.com/cipher387/Dorks-collections-list) — multi-engine meta-list
- [My Web-Security-Google-Dorking](https://github.com/mizazhaider-ceh/Web-Security-Google-Dorking)

**💡 MIHx01's Tips:** `ext:env` alone has found more secrets than most scanners. Operators get deprecated — bookmark the *live* GHDB, not a 2019 blog dump.
> 🦅 *"Google already hacked them. You're just reading the receipts."*

---

## 🔱 Sub-skill 4 — Subdomain Enumeration

**📖 What it is:** finding every hostname under a domain — each one a separate door, and the forgotten ones are rarely patched.

**🛠️ The Ways:**
```bash
# passive (fast, silent) → then probe which are alive
subfinder -d target.com -silent | httpx -silent -title -sc -td

# active brute force when you need more
ffuf -u https://FUZZ.target.com -w subdomains-top1million.txt
```

**📚 Resources:**
- [subfinder](https://github.com/projectdiscovery/subfinder) · [amass](https://github.com/owasp-amass/amass) · [httpx](https://github.com/projectdiscovery/httpx)
- [My Sub-Hunter](https://github.com/mizazhaider-ceh/Sub-Hunter) · [pentrix-recon](https://github.com/mizazhaider-ceh/pentrix-recon)

**💡 MIHx01's Tips:** Always `httpx` your subdomain list — a name in DNS means nothing; a *live* host means everything. Then screenshot them all and eyeball the weird ones.
> 🦅 *"Everyone scans `www`. The money is in `jenkins.old.dev.`."*

---

## 🔱 Sub-skill 5 — Tech Fingerprinting

**📖 What it is:** identifying the exact stack (framework, CMS, server, WAF, versions) so you pick the *right* attacks instead of spraying blindly.

**🛠️ The Ways:**
```bash
whatweb https://target.com                 # stack identification
nuclei -u https://target.com -t technologies/   # template-based fingerprinting + known CVEs
```
Read response headers, cookies (`PHPSESSID`, `JSESSIONID`), error pages, and favicon hashes — each leaks the stack.

**📚 Resources:**
- [whatweb](https://github.com/urbanadventurer/WhatWeb) · [Wappalyzer](https://www.wappalyzer.com/) · [nuclei](https://github.com/projectdiscovery/nuclei)

**💡 MIHx01's Tips:** Fingerprint *before* you exploit. Firing WordPress payloads at a Django app is how you waste a day and trip every alarm.
> 🦅 *"Know the lock before you pick it. A favicon hash can ID the whole CMS."*

---

## 🎯 The Recon One-Liner To Remember

```bash
subfinder -d target.com -silent | httpx -silent | nuclei -silent
```
Subdomains → live hosts → known vulns, in one pipe. That's the heartbeat of modern recon.

---

[🦅 ← Codex Home](../README.md) · [Next: Web Exploitation →](02-web.md)

> 🦅 *"You can't hit what you can't see. Now you see everything."* — **MIHx01**
