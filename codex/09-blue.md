![h](https://capsule-render.vercel.app/api?type=soft&color=0:1c92d2,100:0a2342&height=90&section=header&text=Blue%20Team%20%26%20Forensics&fontSize=32&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 09 of 10**

> 🦅 *"Red teams get the glory. Blue teams get the paycheck — and there are ten times as many of those jobs."* — **MIHx01**

The defender's craft, and the secret to being a *great* attacker: knowing exactly what traces every technique leaves.

```mermaid
flowchart LR
    A[Attack Happens] --> T[Telemetry: Sysmon/logs]
    T --> S[SIEM aggregates]
    S --> H[Hunt: hypothesis → query]
    H --> D[Detect & write Sigma rule]
    D --> R[Respond + Forensics]
```

---

## 🔱 Sub-skill 1 — Digital Forensics & IR

**📖 What it is:** reconstructing what happened from the evidence left behind — memory, disk, registry, logs. Order of volatility: capture RAM before disk.

**🛠️ The Ways:**
```bash
vol -f mem.raw windows.pslist      # processes
vol -f mem.raw windows.netscan     # connections (find the C2)
vol -f mem.raw windows.malfind     # injected code
```

**📚 Resources:** [Volatility 3](https://github.com/volatilityfoundation/volatility3) · [Autopsy](https://www.autopsy.com/) · [Eric Zimmerman's Tools](https://ericzimmerman.github.io/) · My [registry](https://github.com/mizazhaider-ceh/windows-registry-forensics-incident-response-lab) & [event-log](https://github.com/mizazhaider-ceh/windows-events-forensics-incident-response-lab) labs

**💡 MIHx01's Tips:** Memory holds what disk never does — decrypted data, injected code, live C2 connections. Dump RAM *first*, always.
> 🦅 *"The attacker wiped the disk and felt clever. The attacker forgot about RAM."*

---

## 🔱 Sub-skill 2 — Malware Analysis

**📖 What it is:** taking a sample apart safely — static (don't run it) then dynamic (detonate in isolation).

**🛠️ The Ways:**
```bash
file sample.exe; sha256sum sample.exe        # identify + hash
strings -n 8 sample.exe | less               # URLs, IPs, commands often hide here
# then detonate in an isolated VM with ProcMon + Wireshark watching
```

**📚 Resources:** [REMnux](https://remnux.org/) · [FLARE-VM](https://github.com/mandiant/flare-vm) · [YARA](https://virustotal.github.io/yara/) · [Any.run](https://any.run/) · [MalwareUnicorn RE101](https://malwareunicorn.org/#/workshops)

**💡 MIHx01's Tips:** **Isolated VM, snapshots, no bridged network — always.** Imports tell the story before you run anything: `InternetOpenUrl` + `RegSetValue` = a downloader with persistence.
> 🦅 *"Detonating malware on your main machine is how you become the case study. Snapshot first."*

---

## 🔱 Sub-skill 3 — Threat Hunting & Detection

**📖 What it is:** assume the attacker is already inside; hunt for them with hypotheses, then codify what you find into detections.

**🛠️ The Ways:** form a hypothesis from [MITRE ATT&CK](https://attack.mitre.org/) → query your SIEM → triage → write a [Sigma](https://github.com/SigmaHQ/sigma) rule so it's automatic next time.
```yaml
detection:
  selection:
    Image|endswith: '\rundll32.exe'
    CommandLine|contains: 'javascript:'
  condition: selection
```

**📚 Resources:** [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) + [SwiftOnSecurity config](https://github.com/SwiftOnSecurity/sysmon-config) · [Wazuh](https://wazuh.com/) · [Blue Team Labs Online](https://blueteamlabs.online/) · [LetsDefend](https://letsdefend.io/) · [The DFIR Report](https://thedfirreport.com/)

**💡 MIHx01's Tips:** Run your own attack in a lab, then hunt it — that attack-then-detect loop is the fastest way to master *either* side. That's the purple path.
> 🦅 *"A detection you wrote after catching your own attack is worth a hundred you copied off a blog."*

---

[🦅 ← Codex Home](../README.md) · [Next: The Craft →](10-craft.md)

> 🦅 *"Learn to defend and you'll attack twice as well. The best hunters were predators first."* — **MIHx01**
