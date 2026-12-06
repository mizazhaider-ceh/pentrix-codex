![h](https://capsule-render.vercel.app/api?type=soft&color=0:f12711,100:f5af19&height=90&section=header&text=System%20Exploitation&fontSize=32&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 04 of 10**

> 🦅 *"Getting a shell is the handshake. Getting root is the actual conversation."* — **MIHx01**

> ⚠️ Privilege escalation is taught here on your own machines, VulnHub/HTB labs, or authorized engagements only.

---

## 🔱 Sub-skill 1 — Linux Privilege Escalation

**📖 What it is:** going from a low-priv shell to root by finding the one misconfig the admin left behind. The box already contains your path — enumerate it out.

**🛠️ The Ways:**
```bash
# enumerate (then READ the output, don't just scroll)
curl -L .../linpeas.sh | sh

# the four highest-yield manual checks
find / -perm -4000 -type f 2>/dev/null     # SUID binaries → cross-check GTFOBins
sudo -l                                     # what can you run as root?
cat /etc/crontab                            # writable scheduled scripts?
uname -a                                    # kernel exploit (last resort)
```

**📚 Resources:** [GTFOBins](https://gtfobins.github.io/) · [HackTricks Linux PrivEsc](https://book.hacktricks.xyz/linux-hardening/privilege-escalation) · [PEASS-ng](https://github.com/peass-ng/PEASS-ng) · [TryHackMe Linux PrivEsc](https://tryhackme.com/room/linuxprivesc)

**💡 MIHx01's Tips:** Every SUID binary → look it up on GTFOBins. That single habit solves most Linux privesc. 90% of "I'm stuck" is enumeration you skipped, not an exploit you lack.
> 🦅 *"Root isn't hiding. It's sitting in a world-writable cron job, waiting for you to notice."*

---

## 🔱 Sub-skill 2 — Windows Privilege Escalation

**📖 What it is:** same goal, different OS — misconfigs (quiet) before kernel exploits (loud).

**🛠️ The Ways:**
```powershell
.\winPEASx64.exe                            # enumerate
whoami /priv                                # SeImpersonate? → potato attacks to SYSTEM
systeminfo                                  # build → map to known CVEs
reg query HKLM /f password /t REG_SZ /s     # passwords in the registry
```
Key wins: `SeImpersonatePrivilege`, unquoted service paths, `AlwaysInstallElevated`, stored creds.

**📚 Resources:** [LOLBAS](https://lolbas-project.github.io/) · [HackTricks Windows PrivEsc](https://book.hacktricks.xyz/windows-hardening/windows-local-privilege-escalation) · [TryHackMe Windows PrivEsc](https://tryhackme.com/room/windowsprivesc20)

**💡 MIHx01's Tips:** `SeImpersonatePrivilege` = enabled is a near-guaranteed SYSTEM via the Potato family. Check it the second you land a service shell.
> 🦅 *"Windows gives service accounts a scary privilege and hopes nobody notices. Notice."*

---

## 🔱 Sub-skill 3 — Living Off The Land

**📖 What it is:** using binaries already on the box so you drop nothing new and detection stays blind.

**🛠️ The Ways:** On Linux, abuse `find`, `vim`, `awk` for shells (GTFOBins). On Windows, abuse `certutil` (download), `mshta`/`regsvr32` (execute), `wmic` (recon) — all signed, all trusted, all catalogued in LOLBAS.

**📚 Resources:** [GTFOBins](https://gtfobins.github.io/) · [LOLBAS](https://lolbas-project.github.io/)

**💡 MIHx01's Tips:** The quietest exploit is the one that looks like admin activity. LOLBAS is the art of hiding in plain sight.
> 🦅 *"Why bring a crowbar when the house is full of the owner's own tools?"*

---

## 🔱 Sub-skill 4 — Persistence (concept)

**📖 What it is:** surviving a reboot — understood here so you can **detect** it and so authorized red teams can model real adversaries.

**🛠️ The Ways (for detection):** cron jobs, systemd services, SSH keys (Linux); scheduled tasks, run keys, services, WMI subscriptions (Windows). Each leaves a trace a forensic analyst can find — see [Blue Team & Forensics](09-blue.md).

**📚 Resources:** [MITRE ATT&CK — Persistence](https://attack.mitre.org/tactics/TA0003/) · [HackTricks](https://book.hacktricks.xyz/)

**💡 MIHx01's Tips:** Every persistence mechanism is also a detection opportunity. Learn both sides — it's what makes you a *purple* operator.
> 🦅 *"Persistence is how an attacker says 'I'll be back.' Forensics is how you prove they were."*

---

[🦅 ← Codex Home](../README.md) · [Next: Binary, RE & Fuzzing →](05-binary.md)

> 🦅 *"Low-priv shell today, root by sundown. Enumerate like your flag depends on it — it does."* — **MIHx01**
