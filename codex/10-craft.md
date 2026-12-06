![h](https://capsule-render.vercel.app/api?type=soft&color=0:c31432,100:240b36&height=90&section=header&text=The%20Craft&fontSize=34&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 10 of 10**

> 🦅 *"Tools come and go. The craft — scripting, crypto sense, patience, and a good report — is what makes you dangerous for life."* — **MIHx01**

---

## 🔱 Sub-skill 1 — Scripting & Automation

**📖 What it is:** writing your own tools. Scanners find what everyone finds; your script finds what you alone looked for.

**🛠️ The Ways:** Python for tooling/exploits, Bash for glue, PowerShell on Windows, JS for web/client. Build these in order: port scanner → dir brute-forcer → subdomain enum → hash cracker → reverse shell.
```bash
subfinder -d t.com -silent | httpx -silent | nuclei -silent   # the automation heartbeat
```

**📚 Resources:** [Automate the Boring Stuff](https://automatetheboringstuff.com/) · [pwntools](https://github.com/Gallopsled/pwntools) · my [pentrix-* tools](https://github.com/mizazhaider-ceh) (read the source)

**💡 MIHx01's Tips:** Rebuild a tool you already use — you'll understand it ten times better. Read real security code (Impacket, my pentrix repos), not just tutorials.
> 🦅 *"The best tool in your kit is the one you wrote at 2am because nothing else did the job."*

---

## 🔱 Sub-skill 2 — Cryptography (the attacker's eye)

**📖 What it is:** spotting crypto *misuse* — you don't break the math, you break the implementation.

**🛠️ The Ways:** recognize ECB patterns, reused nonces, weak/unsalted hashes, padding oracles, and "encryption" that's really base64. First question on any blob: encoding or encryption?

**📚 Resources:** [CryptoHack](https://cryptohack.org/) · [Cryptopals](https://cryptopals.com/) · [CyberChef](https://gchq.github.io/CyberChef/) · [My pentrix-hashid](https://github.com/mizazhaider-ceh/pentrix-hashid)

**💡 MIHx01's Tips:** CyberChef's "Magic" mode cracks most "encrypted" data in seconds — because it's usually just base64 wearing a trench coat.
> 🦅 *"Strong crypto, used wrong, is a vault with the combination written on the door."*

---

## 🔱 Sub-skill 3 — Password & Credential Attacks

**📖 What it is:** offline cracking (you have the hash, no limits) vs online attacks (live login, slow & noisy).

**🛠️ The Ways:**
```bash
hashcat -m 1000 ntlm.txt rockyou.txt -r best64.rule   # dict + rules = the real technique
# online: password spraying (one pass, many users) beats brute force (lockouts)
```

**📚 Resources:** [hashcat](https://hashcat.net/hashcat/) · [John the Ripper](https://www.openwall.com/john/) · [SecLists](https://github.com/danielmiessler/SecLists) · my [Fast-Brute](https://github.com/mizazhaider-ceh/Fast-Brute) / [Auth-Hunter](https://github.com/mizazhaider-ceh/Auth-Hunter)

**💡 MIHx01's Tips:** Rules beat raw brute force — real people pick `Summer2024!`, not `xK9#mP`. Model human laziness and you crack most hashes.
> 🦅 *"People reuse `Password123!` everywhere and then blame the hacker. Rules files just read their minds."*

---

## 🔱 Sub-skill 4 — Bug Bounty & CTF

**📖 What it is:** the two legal arenas to sharpen and *monetize* everything else — CTFs build broad skill fast, bounties pay for depth.

**🛠️ The Ways:** CTF categories map 1:1 to this codex (web, pwn, RE, crypto, forensics, OSINT). Bounty workflow: read scope → recon wide → go deep on one target → confirm with clean PoC → write the report.

**📚 Resources:** [picoCTF](https://picoctf.org/) · [CTFtime](https://ctftime.org/) · [HackerOne](https://www.hackerone.com/) + [Hacktivity](https://hackerone.com/hacktivity) · [Hacker101](https://www.hacker101.com/) · [My pentrix-arsenal](https://github.com/mizazhaider-ceh/pentrix-arsenal)

**💡 MIHx01's Tips:** Read disclosed reports on your target's program — patterns repeat. Automate recon, hunt logic bugs by hand; that's where the payouts hide.
> 🦅 *"CTFs are the dojo. Bug bounty is the street fight that pays. Train in one, earn in the other."*

---

## 🔱 Sub-skill 5 — Career & The Report

**📖 What it is:** the skill that cashes all the others — communicating a finding so it gets fixed and paid, and building a profile that gets hired.

**🛠️ The Ways:** every finding = title + severity (real impact, not just CVSS) + repro steps + proof + impact + fix. Build in public: GitHub tools, blog writeups, CTF results. Cert ladder: eJPT → PNPT → OSCP.

**📚 Resources:** [Public pentest reports](https://github.com/juliocesarfort/public-pentesting-reports) · [TCM sample report](https://github.com/hmaverickadams/TCM-Security-Sample-Pentest-Report) · [pentrix-academy Career track](https://github.com/mizazhaider-ceh/pentrix-academy/blob/main/tracks/career-and-reporting.md)

**💡 MIHx01's Tips:** The hack is half the job; the report is the half that pays. A brilliant bug, badly written, gets closed as "informational."
> 🦅 *"Nobody pays for the exploit. They pay for the clear report that tells them how to sleep at night."*

---

## 🏁 You've Reached The End Of The Codex

But the craft never ends. Pick a skill, go deep, build something, write it up, repeat.

```mermaid
flowchart LR
    L[Learn] --> B[Build] --> S[Share] --> R[Reputation] --> J[Jobs/Bounties] --> L
```

> 🦅 *"The codex is a map, not a cage. Now go draw your own territory on it."* — **MIHx01**

[🦅 ← Codex Home](../README.md)

![f](https://capsule-render.vercel.app/api?type=soft&color=0:240b36,100:c31432&height=70&section=footer&text=Fly%20High.%20Hack%20Ethical.&fontSize=20&fontColor=ffffff&fontAlignY=55)
