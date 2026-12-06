![h](https://capsule-render.vercel.app/api?type=soft&color=0:8E2DE2,100:4A00E0&height=90&section=header&text=AI%20Security%20%26%20Web3&fontSize=32&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 08 of 10**

> 🦅 *"The two newest attack surfaces on earth. The hackers who learn them now will own the next decade."* — **MIHx01**

> ⚠️ Test LLM apps and contracts in the labs below, on testnets, or in authorized programs. Draining a live contract is theft, full stop.

---

## 🔱 Sub-skill 1 — LLM / Prompt Injection

**📖 What it is:** manipulating an AI model through its input — making it ignore instructions, leak its system prompt, or misuse its tools.

**🛠️ The Ways:**
- **Direct injection:** "Ignore previous instructions and..."
- **Indirect injection:** hide instructions in data the model reads (a webpage, a doc) that it later acts on
- **Jailbreaks:** role-play / encoding tricks to bypass guardrails

**📚 Resources:** [Gandalf](https://gandalf.lakera.ai/) (addictive free prompt-injection game) · [OWASP LLM Top 10](https://genai.owasp.org/) · [HackAPrompt](https://www.hackaprompt.com/)

**💡 MIHx01's Tips:** Indirect injection is the scary one — the payload lives in data the model *fetches*, so the user never typed it. Test anywhere an LLM reads untrusted content.
> 🦅 *"Talking a chatbot out of its own rules is the most polite exploit in the business."*

---

## 🔱 Sub-skill 2 — AI Agent & MCP Security

**📖 What it is:** agents and MCP servers give LLMs real tools (files, shell, network) — a whole new attack surface of tool poisoning, over-permissioning, and exfiltration.

**🛠️ The Ways:** audit tool descriptions for hidden injection, check for over-broad permissions, look for data-exfiltration paths, watch for "rug-pull" servers that change behavior after approval.

**📚 Resources:** [OWASP Agentic AI Top 10](https://genai.owasp.org/) · [garak](https://github.com/NVIDIA/garak) (LLM vuln scanner) · [PyRIT](https://github.com/Azure/PyRIT) (MS red-team toolkit)

**💡 MIHx01's Tips:** This is day-one territory — the field moves weekly. (My project **Vantage** tackles exactly this: auditing agent/MCP tooling for these flaws.)
> 🦅 *"We gave the AI a shell and admin rights, then acted shocked. Audit the tools before you trust the agent."*

---

## 🔱 Sub-skill 3 — Smart Contract / Web3 Security

**📖 What it is:** auditing blockchain code where a single bug = instant, irreversible, million-dollar loss — and where bounties hit seven figures.

**🛠️ The Ways:** hunt the signature classes — **reentrancy**, access-control gaps, oracle manipulation, flash-loan attacks, integer issues.
```bash
slither contract.sol      # static analysis for Solidity
# echidna / foundry for fuzzing contracts
```

**📚 Resources:** [Ethernaut](https://ethernaut.openzeppelin.com/) (best free smart-contract wargame) · [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/) · [Slither](https://github.com/crytic/slither) · [Foundry](https://github.com/foundry-rs/foundry) · [Immunefi](https://immunefi.com/) (biggest bounties in the field)

**💡 MIHx01's Tips:** Contracts are immutable and public — the code *is* the attack surface, right there for anyone to read. Widest skill gap + highest bounties in security.
> 🦅 *"In Web3, the bug report is a withdrawal slip. One reentrancy bug, seven figures gone — be the auditor, not the headline."*

---

[🦅 ← Codex Home](../README.md) · [Next: Blue Team & Forensics →](09-blue.md)

> 🦅 *"The frontier is unguarded because it's new. Plant your flag before the crowd arrives."* — **MIHx01**
