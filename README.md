# Mihir Ajmera

**GRC engineer · AI GRC and AI security · compliance-as-code.** I ran my access-review tool over [2,830 MCP configs committed to public GitHub](https://mihirajmera.github.io/case-studies/public-mcp-configs/): 95% of their package servers aren't pinned, 2.8% still run archived servers, and 1 in 26 holds a real-looking secret.

<p align="center">
  <a href="https://www.linkedin.com/in/mihirajmera1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:ajmeramihir10@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://mihirajmera.github.io/"><img src="https://img.shields.io/badge/Portfolio%20%26%20writing-0891B2?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio and writing"/></a>
  <a href="https://www.posturanet.com"><img src="https://img.shields.io/badge/PosturaNet-111827?style=for-the-badge" alt="PosturaNet"/></a>
  <img src="https://img.shields.io/badge/Open%20to-GRC%20%7C%20Security%20Compliance%20%7C%20AI%20Governance%20roles-16a34a?style=for-the-badge" alt="Open to GRC, security compliance and AI governance roles"/>
</p>

I'm a **GRC engineer** working to prove one thing: **AI systems can be governed with the same rigor as financial controls.** Every agent's access reviewed, every model release gated, every claim backed by evidence an auditor can re-perform.

I've spent 3+ years in technology risk and compliance (SOX/ITGC, cloud controls, SOC 2, AI risk assessments), sitting between auditors and engineers. Now I build the open-source tooling AI assurance is missing.

> **Operating principles**
> - **Compliance should compile.** Controls are code: versioned, tested, and run continuously, not screenshotted once a quarter.
> - **If it can't be re-performed, it isn't evidence.** Hashed, timestamped, traceable to the raw output, exportable as OSCAL.
> - **A score is an opinion until someone checks it.** Red-team detectors and scanners are evidence *sources*, not verdicts.
> - **AI agents are identities.** They hold tokens, shells and databases; review their access like any privileged user's.

**Roles I'm a fit for:** GRC Engineer · GRC Analyst · AI GRC · AI Governance · AI Compliance · AI Risk · Security Compliance · Cloud Compliance · IT Risk &amp; Controls · Third-Party Risk (TPRM)

---

### ▶️ Start here: one AI agent, three layers of evidence

[![ai-assurance-demo: one command runs three tools on one agent and merges the evidence into one OSCAL bundle](https://raw.githubusercontent.com/Mihirajmera/ai-assurance-demo/main/docs/demo.gif)](https://github.com/Mihirajmera/ai-assurance-demo)

[**ai-assurance-demo**](https://github.com/Mihirajmera/ai-assurance-demo) runs three of my tools on the same agent: its configuration ([agent-access-review](https://github.com/Mihirajmera/agent-access-review)), its signed runtime log ([multiagent-flight-recorder](https://github.com/Mihirajmera/agent-flight-recorder)) and its model gateway ([ai-gateway-audit](https://github.com/Mihirajmera/ai-gateway-audit)). The merged report catches what no single layer can, such as an owner approving her own agent's action. **[Watch the 60-second walkthrough](https://mihirajmera.github.io/assets/video/ai-assurance-demo.mp4)** · **[Read the combined report](https://github.com/Mihirajmera/ai-assurance-demo/blob/main/sample-output/assurance-report.md)**

---

### 🚀 Flagship projects: open-source AI GRC tools

#### 🔐 [agent-access-review](https://github.com/MihirAjmera/agent-access-review): user access reviews for AI agents

[![Tests](https://github.com/Mihirajmera/agent-access-review/actions/workflows/tests.yml/badge.svg)](https://github.com/Mihirajmera/agent-access-review/actions/workflows/tests.yml)
[![Release](https://img.shields.io/github/v/release/Mihirajmera/agent-access-review?color=0891b2)](https://github.com/Mihirajmera/agent-access-review/releases)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Mihirajmera/agent-access-review/badge)](https://scorecard.dev/viewer/?uri=github.com/Mihirajmera/agent-access-review)

Companies recertify every employee's access each quarter, but AI agents now hold GitHub tokens, database passwords, shell access and mailboxes, and almost nobody reviews them. This tool reads MCP configs (Claude Desktop, Cursor, VS Code) and agent manifests, tests each agent against **14 checks**, and produces the packet an auditor expects.

- Flags **unowned agents, stale approvals, over-broad scopes, plaintext secrets and dormant access**, exactly like an ITGC access review.
- Detects **AI exfiltration paths**: agents that read sensitive data, ingest attacker-controlled content and can send data out (OWASP LLM01/LLM02).
- Flags MCP servers that are **archived upstream, pinned to a version with known CVEs, or published as malware** (OSV data, offline).
- Maps to **NIST 800-53, SOC 2, NIST AI RMF, OWASP LLM Top 10**; outputs a sign-off packet, hashed evidence and **OSCAL**.

```bash
pip install agent-access-review && agent-access-review demo
```
**→ [Read a sample review packet](https://github.com/Mihirajmera/agent-access-review/blob/main/sample-output/access-review.md)** (no install needed)

#### 🗡️ [llm-redteam-evidence](https://github.com/MihirAjmera/llm-redteam-evidence): LLM red-team results → audit evidence + release gate

[![Tests](https://github.com/Mihirajmera/llm-redteam-evidence/actions/workflows/tests.yml/badge.svg)](https://github.com/Mihirajmera/llm-redteam-evidence/actions/workflows/tests.yml)
[![Release](https://img.shields.io/github/v/release/Mihirajmera/llm-redteam-evidence?color=0891b2)](https://github.com/Mihirajmera/llm-redteam-evidence/releases)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Mihirajmera/llm-redteam-evidence/badge)](https://scorecard.dev/viewer/?uri=github.com/Mihirajmera/llm-redteam-evidence)

Red-team tools like garak and promptfoo tell you a model *can* be jailbroken. A risk committee needs to know whether that's *acceptable*. This tool maps every attack to a control with a documented risk tolerance and turns tool output into evidence.

- **Risk tolerance per control** (e.g. 0% for system-prompt leakage, 5% for jailbreaks) with a **95% confidence bound**, because "0 failures in 20 attacks" still means the true rate could be 16%.
- **Model release gate**: blocks a new model version that's easier to attack than the approved one. Change management for AI.
- Maps to **OWASP LLM Top 10, MITRE ATLAS, NIST AI 600-1, NIST AI RMF, NIST 800-53**; outputs hashed evidence and **OSCAL**.

```bash
pip install llm-redteam-evidence && redteam-evidence demo
```
**→ [Read a sample assessment](https://github.com/Mihirajmera/llm-redteam-evidence/blob/main/sample-output/v2/report.md)** · **[See the v1 → v2 release gate](https://github.com/Mihirajmera/llm-redteam-evidence/blob/main/sample-output/comparison.md)**

---

### 📈 Impact in practice

<table>
  <tr>
    <td align="center" width="25%"><h2>~30%</h2><sub>less manual evidence collection via Python continuous-controls automation</sub></td>
    <td align="center" width="25%"><h2>40+</h2><sub>AWS / Azure cloud controls assessed and mapped to NIST CSF, CIS &amp; ISO 27001</sub></td>
    <td align="center" width="25%"><h2>25+</h2><sub>control gaps &amp; exceptions driven to closure through risk registers</sub></td>
    <td align="center" width="25%"><h2>20%</h2><sub>fewer overdue SOX/ITGC control actions across annual audit cycles</sub></td>
  </tr>
</table>

---

### 🧰 More projects

| Project | What it does | Stack |
|---|---|---|
| 🆕 [**agent-flight-recorder**](https://github.com/Mihirajmera/agent-flight-recorder) | A policy check on every MCP tool call and a signed, hash-chained log of what each agent did, exported as OSCAL evidence. | Python · MCP · OSCAL |
| 🆕 [**ai-gateway-audit**](https://github.com/Mihirajmera/ai-gateway-audit) | Audits a LiteLLM gateway configuration against tier-0 controls, with hashed evidence and OSCAL output. | Python · LiteLLM · OSCAL |
| ⭐ [**aws-compliance-as-code**](https://github.com/MihirAjmera/aws-compliance-as-code) | Read-only AWS checks, each mapped **once** to NIST 800-53, SOC 2, ISO 27001 &amp; CIS, with SHA-256-hashed evidence and **OSCAL** output. Tested against mocked AWS in CI. | Python · boto3 · OSCAL |
| [**itgc-evidence-automation**](https://github.com/MihirAjmera/itgc-evidence-automation) | Collects access, change and config evidence, tests it against SOX ITGC objectives, and generates an audit bundle plus a **Corrective Action Plan** register. | Python · AWS IAM · AWS Config |
| [**control-gap-analyzer**](https://github.com/MihirAjmera/control-gap-analyzer) | Risk-scores control gaps against the **NIST CSF 2.0** catalog into a prioritized remediation backlog. | Python · pytest |
| [**grc-risk-dashboard**](https://github.com/MihirAjmera/grc-risk-dashboard) | Interactive risk register with KRI/KPI views, remediation aging and exec reporting. | SQL · Streamlit |
| [**guardduty-siem-automation**](https://github.com/MihirAjmera/guardduty-siem-automation) | GuardDuty detection wired to automated quarantine, with a React findings dashboard ([live demo](https://mihirajmera.github.io/guardduty-siem-automation/), sample data). | Terraform · Lambda · React |
| [**iam-zero-trust-security**](https://github.com/MihirAjmera/iam-zero-trust-security) · [**secure-vpc-architecture**](https://github.com/MihirAjmera/secure-vpc-architecture) | Zero Trust IAM and network baselines as code, with automated compliance monitoring. | Terraform · AWS |

**🛰️ [PosturaNet](https://www.posturanet.com)**: my autonomous AWS security remediation platform. It ingests Security Hub and GuardDuty findings, scores risk against NIST CSF 2.0 and MITRE ATT&amp;CK, generates a Terraform fix, and applies it through CI/CD only after a human approves.

---

### ✍️ Writing

I write about AI agent security and AI governance, read as an auditor. Latest:

- [What 2,830 public MCP configs run with](https://mihirajmera.github.io/case-studies/public-mcp-configs/) (case study)
<!-- BLOG-POST-LIST:START -->
- **[My OSCAL passed validation and pointed at nothing](https://mihirajmera.github.io/blog/my-oscal-passed-validation-and-pointed-at-nothing/)** · Dec 8
- **[One line turns your AI gateway into a prompt archive, and nothing empties it](https://mihirajmera.github.io/blog/one-line-turns-your-ai-gateway-into-a-prompt-archive/)** · Dec 7
- **[Three laptops went into my access review. One came out with evidence.](https://mihirajmera.github.io/blog/three-laptops-went-in-one-came-out/)** · Nov 25
- **[I deleted the last six lines of a signed agent log and it still verified](https://mihirajmera.github.io/blog/i-deleted-the-last-six-lines-and-the-log-still-verified/)** · Nov 24
- **[The 30-line diff between a failing and a passing AI gateway](https://mihirajmera.github.io/blog/the-30-line-diff-that-hardens-an-ai-gateway/)** · Nov 23<!-- BLOG-POST-LIST:END -->

More at **[mihirajmera.github.io/blog](https://mihirajmera.github.io/blog/)** · [RSS](https://mihirajmera.github.io/feed.xml)

---

### 🧭 How I approach GRC

```mermaid
flowchart LR
    R[Requirement<br/>NIST · ISO · SOC 2] --> M[Map once<br/>control crosswalk]
    M --> T[Test as code<br/>Python · APIs]
    T --> E[Evidence<br/>hashed · timestamped · OSCAL]
    E --> D[Report<br/>KRIs · dashboards]
    D --> X[Remediate<br/>tickets · Terraform]
    X --> T
```

---

### 💼 Track record

<details open>
<summary><b>GRC Engineer</b> · Jun 2025 – Present</summary>
<br/>

- **AI governance:** AI risk and impact assessments under the **NIST AI RMF**, covering security, privacy, accountability, transparency and reliability, with AI risks tracked in the same register as security risk.
- **Cloud controls:** assessed **40+** AWS/Azure controls (AWS Config, CloudTrail, Security Hub, IAM) against NIST CSF, CIS and ISO 27001 and drove remediation.
- **Automation and policy-as-code:** Python evidence collection for continuous controls monitoring (**~30%** less manual effort); compliance checks embedded in **Terraform + GitHub Actions**.
- **SOC 2, TPRM and reporting:** SOC 2 evidence and exceptions, vendor risk assessments, and risk registers that closed **25+** control gaps.

</details>

<details>
<summary><b>GRC Analyst</b> · Jan 2022 – Jul 2024</summary>
<br/>

- Technology risk assessments across **15+** business applications.
- Tested design and operating effectiveness of **~50 controls per cycle**.
- Control mapping to NIST CSF, NIST 800-53, COBIT and PCI DSS; ISO 27001 policy reviews.
- **SOX/ITGC** audit readiness; reduced overdue control actions by **20%**.
- Identity and vulnerability control reviews; SQL-driven KRI/KPI reporting (**~15%** less manual effort).

</details>

---

### 🛠️ Toolkit

| Domain | Tools &amp; Frameworks |
|---|---|
| **Frameworks** | NIST CSF · NIST 800-53 · NIST AI RMF · NIST AI 600-1 · ISO 27001 · SOC 2 · PCI DSS · SOX/ITGC · CIS · COBIT · OWASP LLM Top 10 · MITRE ATLAS |
| **GRC Platforms** | ServiceNow GRC · RSA Archer · OneTrust · SailPoint · Qualys · Jira · Confluence |
| **Cloud Security** | AWS Config · CloudTrail · Security Hub · GuardDuty · IAM · Azure |
| **Automation** | Python · Terraform · GitHub Actions · Policy-as-Code · OSCAL |
| **AI Security** | AI risk &amp; impact assessments · MCP / AI agent access review · LLM red-team evidence (garak &amp; promptfoo output) |
| **Risk Analytics** | SQL · Power BI · Streamlit · KRI/KPI reporting |

---

### 🎓 Education &amp; Certifications

**MS, Cybersecurity**, University of Maryland, Baltimore County (UMBC) · *Aug 2024 – May 2026*<br/>
**Bachelor's, Computer Engineering (Honors in Cybersecurity)**, University of Mumbai · *Aug 2020 – May 2024*

<p>
  <img src="https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate-FF9900?style=flat-square" alt="AWS Solutions Architect Associate"/>
  <img src="https://img.shields.io/badge/CompTIA-Security%2B%20(SY0--701)-C8202F?style=flat-square&logo=comptia&logoColor=white" alt="CompTIA Security+"/>
  <img src="https://img.shields.io/badge/ISACA-CMMI%20Certified%20Practitioner-1E3A8A?style=flat-square" alt="ISACA CMMI Certified Practitioner"/>
  <img src="https://img.shields.io/badge/Google-Cybersecurity%20Professional-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Cybersecurity Professional"/>
</p>

---

### 📫 Let's talk

Hiring for **GRC engineering, security compliance, cloud governance or AI governance**? I'd like to hear about it. Happy to talk compliance-as-code, OSCAL, AI agent security, or making SOC 2 less painful.

<p align="center">
  <a href="https://www.linkedin.com/in/mihirajmera1/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/></a>
  <a href="mailto:ajmeramihir10@gmail.com"><img src="https://img.shields.io/badge/ajmeramihir10%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email ajmeramihir10@gmail.com"/></a>
</p>

