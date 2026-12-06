![h](https://capsule-render.vercel.app/api?type=soft&color=0:0f3443,100:34e89e&height=90&section=header&text=Mobile%2C%20IoT%20%26%20Hardware&fontSize=30&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 07 of 10**

> 🦅 *"Everyone's testing web apps. The device in your pocket and the camera on your wall? Barely anyone. Go where the competition isn't."* — **MIHx01**

> ⚠️ Analyze only apps/devices you own or are authorized to test. Buy cheap second-hand IoT gear to practice.

---

## 🔱 Sub-skill 1 — Mobile App Security (Android/iOS)

**📖 What it is:** testing the app on the device — static (decompile the APK/IPA) and dynamic (hook it at runtime).

**🛠️ The Ways:**
```bash
# static: automated analysis of an APK
# upload to MobSF, or:
apktool d app.apk && grep -rniE "key|secret|password" app/
# dynamic: hook functions live with Frida (bypass root/SSL-pin checks)
```

**📚 Resources:** [OWASP MASTG](https://mas.owasp.org/MASTG/) (the methodology + built-in crackmes) · [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) · [Frida](https://frida.re/) · [My apk-security-pipeline](https://github.com/mizazhaider-ceh/apk-security-pipeline)

**💡 MIHx01's Tips:** Decompile first and grep for secrets — devs *love* hardcoding API keys in mobile apps because "nobody looks there." They look there.
> 🦅 *"A mobile app is a web client that trusts itself way too much. Decompile it and read its diary."*

---

## 🔱 Sub-skill 2 — Firmware Analysis

**📖 What it is:** extracting and analyzing a device's firmware — often full of plaintext secrets, hardcoded creds, and old vulnerable binaries. **No special hardware needed.**

**🛠️ The Ways:**
```bash
binwalk -e firmware.bin                              # extract the filesystem
grep -rniE "password|api_key|private" _firmware.extracted/
# then reverse interesting binaries in Ghidra
```

**📚 Resources:** [binwalk](https://github.com/ReFirmLabs/binwalk) · [OWASP FSTM](https://github.com/scriptingxss/owasp-fstm) · [IoTGoat](https://github.com/OWASP/IoTGoat) · [Firmware Analysis Toolkit](https://github.com/attify/firmware-analysis-toolkit)

**💡 MIHx01's Tips:** Firmware analysis is the most accessible path to a *hardware* CVE — pure software skills, no soldering iron required. Download a vendor's firmware update and `binwalk` it.
> 🦅 *"Vendors ship their secrets inside firmware updates and hope nobody runs `binwalk -e`. Run `binwalk -e`."*

---

## 🔱 Sub-skill 3 — Hardware / Chip-Level (UART, JTAG, SPI)

**📖 What it is:** talking to the physical board — serial debug consoles and chip interfaces that often hand you a root shell or let you dump flash directly.

**🛠️ The Ways:** find UART pads (often an open root console), use JTAG/SWD to dump firmware off the chip, clip onto SPI flash and read it with `flashrom`. Needs ~$10–30 of hardware (USB-UART adapter, Bus Pirate).

**📚 Resources:** [HackTricks Hardware](https://book.hacktricks.xyz/hardware-physical-access) · [flashrom](https://www.flashrom.org/) · [OWASP IoT Top 10](https://owasp.org/www-project-internet-of-things-top-10/)

**💡 MIHx01's Tips:** Four unlabeled pads on a board are very often UART — and very often an open root shell. A cheap logic analyzer finds the pinout.
> 🦅 *"The manufacturer left a debug port on the board 'for testing.' Thanks. I'm testing."*

---

[🦅 ← Codex Home](../README.md) · [Next: AI Security & Web3 →](08-ai-web3.md)

> 🦅 *"Fewer hackers, softer targets, real CVEs. The physical world is the last frontier."* — **MIHx01**
