![h](https://capsule-render.vercel.app/api?type=soft&color=0:ff9966,100:ff5e62&height=90&section=header&text=Cloud%2C%20Containers%20%26%20DevSecOps&fontSize=26&fontColor=ffffff)

[🦅 ← Codex Home](../README.md) · **Skill 06 of 10**

> 🦅 *"Everyone moved to the cloud. Almost nobody locked the door behind them. That's your opportunity — and their liability."* — **MIHx01**

> ⚠️ Practice on accounts/clusters you own or the free labs below. CloudGoat deploys real (billable) AWS resources — use a dedicated low-spend account.

---

## 🔱 Sub-skill 1 — Cloud Misconfiguration (AWS/GCP)

**📖 What it is:** the cloud rarely gets "hacked" — it gets *misconfigured*. Public buckets, over-permissioned IAM, exposed metadata.

**🛠️ The Ways:** enumerate public S3 buckets, abuse over-broad IAM policies to escalate, hit the metadata endpoint (`169.254.169.254`) via SSRF to steal role credentials.

**📚 Resources:**
- [flAWS.cloud](http://flaws.cloud/) + [flAWS2.cloud](http://flaws2.cloud/) — the original free AWS CTFs
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) — vulnerable-by-design AWS (billable)
- [HackTricks Cloud](https://cloud.hacktricks.xyz/)

**💡 MIHx01's Tips:** IAM is where cloud breaches live. A role that can `iam:PassRole` + `lambda:CreateFunction` is often a quiet path to admin.
> 🦅 *"The cloud is just someone else's computer — with your data and their intern's IAM policy."*

---

## 🔱 Sub-skill 2 — Container Escapes (Docker)

**📖 What it is:** a container is isolation, not a security boundary. Misconfigure it and a contained shell becomes a host shell.

**🛠️ The Ways:**
```bash
ls -la /var/run/docker.sock   # mounted socket inside a container = host root
capsh --print                 # dangerous capabilities? (CAP_SYS_ADMIN)
```
Escape routes: mounted docker socket, `--privileged`, dangerous caps, host paths mounted in.

**📚 Resources:** [HackTricks Docker Escape](https://book.hacktricks.xyz/linux-hardening/privilege-escalation/docker-security) · [amicontained](https://github.com/genuinetools/amicontained)

**💡 MIHx01's Tips:** First thing in any container shell: check for that docker socket. If it's there, you're already root on the host — you just don't know it yet.
> 🦅 *"A container feels like a locked room. Sometimes the key's been left inside with you."*

---

## 🔱 Sub-skill 3 — Kubernetes Attacks

**📖 What it is:** abusing the orchestrator — over-permissioned service accounts, exposed components, plaintext secrets.

**🛠️ The Ways:**
```bash
kubectl auth can-i --list      # what can this pod's service account do?
kubectl get secrets -A         # can you read the crown jewels?
```

**📚 Resources:** [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/) (the best free K8s lab) · [kube-hunter](https://github.com/aquasecurity/kube-hunter) · [Peirates](https://github.com/inguardians/peirates)

**💡 MIHx01's Tips:** `can-i --list` from a compromised pod tells you the whole game in one command. RBAC misconfigs are the AD attack paths of the cloud-native world.
> 🦅 *"Kubernetes: where one over-privileged pod quietly owns the whole cluster, and everyone's surprised."*

---

## 🔱 Sub-skill 4 — DevSecOps & CI/CD Attacks

**📖 What it is:** pipelines run code with powerful credentials — compromise the pipeline, own production. Also: building security *into* the pipeline.

**🛠️ The Ways:** poisoned pipeline execution (malicious build step via PR), leaked CI secrets in logs, dependency confusion. **Defense:** gate every push with secret scanning, SAST, SCA, and container scanning.
```yaml
- run: semgrep ci --config auto    # SAST gate that fails the build on new bugs
```

**📚 Resources:** [OWASP Top 10 CI/CD Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) · [Trivy](https://github.com/aquasecurity/trivy) · [gitleaks](https://github.com/gitleaks/gitleaks) · [My pentrix-secrets](https://github.com/mizazhaider-ceh/pentrix-secrets)

**💡 MIHx01's Tips:** CI tokens are gold — they often push to prod and read every secret. A build log that echoes an env var is a disclosed credential.
> 🦅 *"Why break into production when the pipeline will carry you there with a valid badge?"*

---

[🦅 ← Codex Home](../README.md) · [Next: Mobile, IoT & Hardware →](07-mobile-iot.md)

> 🦅 *"The perimeter dissolved into the cloud. The misconfigs came along for the ride."* — **MIHx01**
