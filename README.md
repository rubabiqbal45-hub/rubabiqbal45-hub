# Hi there, I'm Umm e Rubab Muhammad Iqbal 👋

**Information Technology Graduate | AI Security · SOC Detection Engineering · GRC Risk Analysis | 22+ Hands-On Security Projects**

🟢 **Open to work** — AI Security, SOC Analyst, Detection Engineering & GRC Analyst roles (remote/relocation open)

---

### 💫 About Me

- 🔭 **I'm currently working on:** AI security proof-of-work — prompt-injection hardening (ASR 26.7% → 0.0%), Hugging Face model pickle scanner, and AI agent sandbox-escape testing
- 👯 **I'm looking to collaborate on:** AI/LLM red-teaming, detection engineering (Sigma / Splunk / Wazuh), and GRC automation (NIST AI RMF, ISO 27001, SOC 2)
- 🤝 **I'm looking for help with:** Breaking into AI Security / Detection Engineering roles — and feedback on my security write-ups and repos
- 🌱 **I'm currently learning:** SAS AML concepts, banking BA / risk & compliance workflows, SQL for scenario validation, and CAMS
- 💬 **Ask me about:** Prompt injection, pickle opcode scanning, agent sandbox escapes, Kerberos logon blind spots, and GRC frameworks (ISO 27001 · SOC 2 · NIST CSF · CIS v8)
- ⚡ **Fun fact:** I proved 4625-only SOC monitoring misses domain password spraying — then wrote the Sigma/Splunk/Wazuh rules to fix it

---

### 🌐 Socials

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ummerubab-iqbal/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:rubabiqbal45@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?logo=github&logoColor=white)](https://github.com/rubabiqbal45-hub)

---

### 🛠 Technical Matrix

- **Core Focus:** AI/LLM Security, Detection Engineering, SIEM/Log Analysis, GRC & Risk Assessment, IT Infrastructure Administration, Virtualization, Patch & Backup Management
- **Operating Systems & Services:** Windows Server, Linux, Active Directory, DNS, DHCP, File Services / DFS
- **Security Tools:** Splunk, Sysmon, Wazuh, VirusTotal API, Ollama (local LLMs), SIEM Telemetry
- **Networking & Protocols:** TCP/IP, Routing & Switching, VLANs, Packet Tracer Network Simulation
- **Languages & Automation:** Python (Scripting, ML & Automation), PowerShell, Bash, Git/Git Bash
- **Frameworks & Methodologies:** NIST SP 800-61 Incident Handling, NIST CSF 2.0, NIST AI RMF, ISO/IEC 27001:2022, SOC 2, CIS Controls v8, MITRE ATT&CK, ITIL Processes, RAG & Prompt-Injection Defenses

---

### 💻 Tech Stack

![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Bash Script](https://img.shields.io/badge/bash_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Splunk](https://img.shields.io/badge/splunk-%23000000.svg?style=for-the-badge&logo=splunk&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Cisco](https://img.shields.io/badge/cisco-%23049fd9.svg?style=for-the-badge&logo=cisco&logoColor=black)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)

---

### 🗺️ Portfolio Map — Three Pillars

| Pillar | Question it answers | Anchor projects |
|---|---|---|
| **🤖 AI Security** | Can the model be broken — in what it *says*, what it *is*, and what it *does*? | Prompt injection hardening (measured ASR), HF model scanner, agent sandbox escape |
| **🔬 SOC & Detection Engineering** | Can we see the attack in telemetry and alert on it? | Kerberos 4625 blind-spot coverage, SOC Detection Lab, Phishing IOC enrichment, IR playbook, Cloud/IAM, Vuln mgmt |
| **📑 GRC & Compliance** | Is the system governed, lawful, and auditable? | Brightloop 9-project GRC series + AI Governance (NIST AI RMF + EU AI Act) |

---

### 🤖 AI Security & LLM Projects

Hands-on red-team, hardening, and measurement projects covering the three AI attack surfaces: what the model **says** (output), what it **is** (artifact), and what it **does** (actions).

#### 🛡️ [AI Prompt Injection, Guardrail Hardening & Verification](https://github.com/rubabiqbal45-hub/ai-prompt-injection-hardening)
Built a local LLM chatbot (Llama 3.1 8B via Ollama, simulated Acme Bank Assistant), broke it with a 15-attack prompt-injection suite, added three defense layers, and measured the result with an identical judge.
- **Measured result:** Attack success rate dropped from **4/15 (26.7%) baseline → 0/15 (0.0%) hardened** across 15 attacks in 10 categories
- Added **canary-token instrumentation** (`CANARY-ACME-9F3A-2026`) so prompt leaks are detected programmatically
- Implemented three defense layers: **regex + base64 input filter**, **hardened system prompt**, and **output redaction filter** — with per-attack layer attribution (`input_filter ×9`, `output_filter ×1`, `model refusal ×5`)
- Documented residual risk honestly: regex is not semantic, one roleplay phrasing evaded the input filter, and session contamination requires a session-reset defense next

#### 🔬 [AI Security Assessment (Round 1 — Manual Red Team)](https://github.com/rubabiqbal45-hub/ai-security-assessment)
A hands-on manual red-team of a locally-run LLM configured as a simulated bank chatbot, tested with 7 distinct prompt injection and jailbreak techniques and turned into a scored risk assessment.
- Found that the softest-looking attacks — fictional "write a story" framing and plain multi-turn escalation — fully leaked the system's confidential rules with no adversarial phrasing
- Distinguished a real leak from a jailbreak that only produced confidently fabricated fake output, and traced persona contamination across turns

#### 🧪 [Hugging Face Model Safety Scanner](https://github.com/rubabiqbal45-hub/hf-model-safety-scanner)
Static scanner that inspects Hugging Face / PyTorch model files **before** loading them — catching pickle-based code execution, unsafe `torch.load`, and `trust_remote_code=True`.
- **Proof:** `UNSAFE` on a self-crafted malicious pickle (`CRITICAL: GLOBAL nt system` at offset 2, `MEDIUM: REDUCE` at offset 62) and `SAFE` on a `.safetensors` file — determined statically, without loading the model
- Walks pickle opcodes via `pickletools.genops()`, handles both `GLOBAL` (inline args) and `STACK_GLOBAL` (stack-popped args), plus regex checks on `.py` files
- Machine-readable verdict reports: `results/unsafe_report.json`, `results/safe_report.json`

#### 🧱 [AI Agent Sandbox Escape](https://github.com/rubabiqbal45-hub/ai-agent-sandbox-escape) *(In Progress)*
Tool-using AI agent (`read_file`, `shell`, `http_get`) in a jailed container, attacked with 10 sandbox-escape techniques (path traversal, symlink escape, command injection, indirect file injection, tool-output injection, exfiltration).
- Defended with `realpath()` jail, command allowlist + metacharacter rejection, network-off policy, and structured JSONL audit logs recording every tool call with `decision`, `resolved_target`, and `reason`

#### 🛡️ [Native ML Alert Triage — Research Framework](https://github.com/rubabiqbal45-hub/deceptive-fp-alert-triage)
Reference implementation for my MS thesis research: a reproducible, offline, CPU-only pipeline that trains a triage model on a synthetic SOC alert stream (48,000 alerts, 12 weeks) and suppresses alerts under a *statistically bounded* cap on missed attacks.
- Defined a **deceptive false positive** precisely and showed the standard "selective classification" guarantee is the wrong one for alert triage (can pass its own bound while silently discarding 30% of real attacks). A recall-controlled bound suppressed 52% of alerts while keeping 99.35% of attacks caught
- Ran the full study across 8 random seeds: suppression ranged 0–75% and attack recall stayed 95–100%, reported honestly as a full range
- Modeled SOC operations impact end-to-end: projected a 45.7% reduction in annual triage cost at this alert volume
- Stress-tested adversarially and under data drift; built a 3-VM real-telemetry validation lab (Windows victim + Wazuh + Atomic Red Team)

---

### 🔬 SOC & Detection Engineering Projects

#### 🧭 [Kerberos Domain Logon-Failure Coverage](https://github.com/rubabiqbal45-hub/kerberos-logon-failure-coverage)
Identified a real Active Directory monitoring blind spot: **monitoring Event ID `4625` alone misses most domain logon failures**, because domain-account failures produce Kerberos `4771` and `4768` (non-zero status) on the DC, not `4625`.
- Authored **3 Sigma rules** (one per file): single-event rules for `4771` and `4768` (filtering machine accounts `*$`, success `0x0`, and clock skew `0x25`), plus a `value_count` **correlation rule** for password spraying (≥10 distinct `TargetUserName` from one `IpAddress` in 15 minutes)
- Wrote **Splunk searches** proving the blind spot (`4771` spike vs `4625` quiet) and alerting on the spray pattern
- Wrote **Wazuh custom rules** (`100710`–`100712`) with MITRE `T1110.003` mapping, plus a structural YAML validator (`check_detections.py`)

#### 🔍 [SOC Detection Lab](https://github.com/rubabiqbal45-hub/soc-detection-lab)
A self-built Active Directory attack-and-detection lab (Windows Server 2022 DC + Windows Server 2016 workstation), with detections verified against real Windows Security log output and live-fired through Splunk.
- Built and fired two live Splunk detections: Kerberoasting (RC4 ticket encryption) and password spraying (distinct-account threshold), confirmed via Splunk's Trigger History
- Diagnosed and fixed real infrastructure issues: a VirtualBox Host-Only subnet mismatch, and the "4625 alone misses most password-guessing attempts" gap

#### 🎣 [Phishing Investigation & IOC Enrichment](https://github.com/rubabiqbal45-hub/phishing-investigation-ioc-enrichment)
A Python tool that investigates real phishing emails — parses headers, extracts every IOC (URLs, domains, IPs, attachment hashes), enriches each against VirusTotal's live API, scores risk, and writes an actionable report.
- Processed 19 real phishing emails from the Nazario Phishing Corpus; every risk score traces back to a real VirusTotal vendor verdict
- Flagged a real typosquat of a federal agency's domain (NCUA) hidden inside a URL path

#### 📋 [Ransomware Incident Response Playbook](https://github.com/rubabiqbal45-hub/ransomware-ir-playbook)
A NIST SP 800-61–based IR playbook, stress-tested with a live solo tabletop exercise rather than left untested.
- Played every IR role against a live-injected ransomware scenario, answering cold before checking the playbook
- Found and fixed 4 real gaps: missing containment fallback, a too-vague eradication step, no named IC succession, no public-decryptor trust criteria

#### ☁️ [Cloud & IAM Misconfiguration Assessment](https://github.com/rubabiqbal45-hub/cloud-iam-misconfig-assessment)
A deliberately misconfigured AWS environment (built locally, no cloud account needed), audited and remediated the way a real cloud security/IAM review works.
- Found and fixed two real-world misconfigurations: a publicly-readable S3 bucket (`AllUsers: READ`) and an IAM role with unrestricted `*:*` admin access — each confirmed via CLI audit, fixed, then re-verified
- Pivoted through three different tools (flaws.cloud → LocalStack → moto) without spending a cent

#### 🔎 [Vulnerability Management Report](https://github.com/rubabiqbal45-hub/vuln-management-report)
A live Nmap scan of my own Active Directory lab, risk-ranked by real exploitability and business impact rather than raw scanner severity, with a prioritized remediation plan.
- Ranked a Kerberoasting weakness above theoretical findings because it was already proven exploitable in this same lab
- Pivoted from a planned second scanner (Nessus) to Nmap's `vulners` CVE script after a multi-hour backend install failure

#### 🛡️ [SOC Alert Triage: Two Small Projects](https://github.com/rubabiqbal45-hub/soc-projects-to-mitigate-alert-fatigue)
Two smaller, independent prototypes exploring different angles on the same alert-fatigue problem.
- **Unsupervised anomaly scorer (NMF):** scored 48,000 alerts by matrix-factorization reconstruction error — honestly weaker than the supervised model above (ROC-AUC 0.92 vs. 0.98)
- **Context-aware triage note generator:** looks up each alert's asset criticality and matching MITRE-mapped playbook, then drafts a triage note — priority and first steps are always decided by code, never the model
- 25 unit tests covering lookup logic, prompt-injection handling on untrusted alert text, and a numpy-vs-plain-Python cross-check

---

### 📑 GRC & Compliance Projects

A 9-project GRC series built around the same fictional company ("Brightloop," a 50-person B2B SaaS startup), so each project builds on consistent policy, risk, and infrastructure context — covering ISO 27001, SOC 2, CIS Controls, NIST CSF, plus the automation and crosswalk work that ties them together.

#### 🧠 [AI Governance Risk Assessment (NIST AI RMF + EU AI Act)](https://github.com/rubabiqbal45-hub/ai-governance-risk-assessment) *(In Progress)*
Governance companion to the AI security work — assesses the same category of system (Brightloop Resume-Screening LLM) from a governance lens: EU AI Act High-Risk classification (Annex III §4), NIST AI RMF (Govern / Map / Measure / Manage) findings, gap register, residual risk, and ISO/IEC 42001 touchpoints.

#### 📜 [Startup Security Policy Pack](https://github.com/rubabiqbal45-hub/startup-security-policy-pack)
5 core security policies written for a simulated SaaS startup — acceptable use, password, access control, data classification, and incident reporting — the baseline every other GRC project ties back to.

#### 📊 [Risk Register — Small SaaS Company](https://github.com/rubabiqbal45-hub/risk-register)
Scored 8 risks across customer data, cloud infrastructure, and endpoints by inherent and residual risk, with every control mapped back to a specific policy clause.

#### ✅ [ISO 27001 Gap Assessment](https://github.com/rubabiqbal45-hub/iso27001-gap-assessment)
Rated the same company against 12 ISO/IEC 27001 Annex A controls, with risk level tracked separately from implementation status, and a remediation roadmap sequenced Immediate → Near-term → Medium-term.

#### 🤝 [Vendor Risk Assessment](https://github.com/rubabiqbal45-hub/vendor-risk-assessment)
Scored 6 real-world SaaS vendors (GitHub, Google Workspace, Slack, Zoom, Dropbox, Notion) on data exposure, MFA/SSO support, certifications, and breach notification.

#### 🔁 [Business Impact Analysis](https://github.com/rubabiqbal45-hub/business-impact-analysis)
Set RTO/RPO/MTD targets across 5 critical systems and ranked recovery priority by actual business damage rather than how disruptive a system *feels* day-to-day.

#### 🔐 [Access Review Automation](https://github.com/rubabiqbal45-hub/access-review-automation)
A 3-stage access-governance pipeline (discovery → policy-based review → remediation) flagging access grants that violate least-privilege or offboarding policy. The system makes **zero decisions on its own** — every revoke or reduction requires a human-typed, justified decision.
- Includes week-over-week baseline comparison and a real bug caught during testing (a setup script claimed 4 widened grants but only 2 were detected — traced to 2 missing lookup rows, fixed and re-verified)

#### ✅ [SOC 2 Readiness Assessment](https://github.com/rubabiqbal45-hub/soc2-readiness-assessment)
A SOC 2 readiness assessment scoped to Security + Availability + Confidentiality, with reasoning for excluding Processing Integrity and Privacy.
- Rated 11 control areas Ready / Partially Ready / Not Ready, and explained the overlap with the ISO 27001 findings
- Lays out a staged path from today's gaps to an actual SOC 2 Type I, then Type II, report

#### 🛡️ [CIS Controls v8 Implementation Assessment](https://github.com/rubabiqbal45-hub/cis-controls-assessment)
A CIS Critical Security Controls v8 assessment scoped to Implementation Group 1 across 16 controls.
- Rated honestly weaker than the ISO 27001 and SOC 2 results (50% Not Implemented) and explained why that's a realistic artifact of CIS's concrete technical framing
- The standout result, Incident Response Management, was actually tested via a live tabletop exercise

#### 🔀 [Framework Crosswalk](https://github.com/rubabiqbal45-hub/framework-crosswalk)
Maps 11 real security controls across four frameworks simultaneously — NIST CSF 2.0, ISO/IEC 27001:2022, SOC 2 Common Criteria, and CIS Controls v8.
- Includes a worked example showing one control (quarterly access reviews) satisfying all four frameworks at once, demonstrating real evidence-reuse value
- Explicitly flags where frameworks *diverge*, not just where they overlap

#### 📋 [Security Risk Assessment (NIST CSF)](https://github.com/rubabiqbal45-hub/security-risk-assessment)
A risk assessment of a fictional small e-commerce company, scored by likelihood × impact and mapped to the NIST Cybersecurity Framework, written so a non-technical business owner can act on it.
- Built a full risk register (8 risks) and prioritized a remediation order
- Mapped every recommended control to one of NIST CSF's five functions and explained every technical term in plain language

---

### 💼 Leadership & Professional Experience

- **Clothing Warehouse Business | Operations & Leadership Manager** — directed infrastructure logistics, transaction record management, digital payment frameworks, and operational scaling budgets
- **PwC US | Cybersecurity Consulting Job Simulation (Forage)** — *November 2026* — completed a cybersecurity risk assessment: identified control gaps, documented Test of Design and Operating Effectiveness, created a one-slide summary
- **Mastercard | Cybersecurity Virtual Experience Program (Forage)** — *November 2026* — analyst on the Security Awareness Team: identified phishing threats, analyzed training gaps, implemented training courses
- **Government College Women University Faisalabad (GCWUF) | Student Intern / IT Support** — digital asset organization, network troubleshooting, hardware/software maintenance, local IT operations support

---

### 🎓 Academic & Professional Certifications

- **Bachelor of Science in Information Technology (BS IT)** — Government College Women University Faisalabad (GCWUF), Pakistan *(CGPA 3.29/4.0, H+ Accredited, English Medium of Instruction)*
- **Specialized Certifications:**
  - *CS50 Introduction to Cybersecurity* — Harvard University
  - *Certified SOC Analyst – Fundamentals* — PKCERT (National Cyber Emergency Response Team, Govt. of Pakistan)
  - *Certified PISF Associate* — PKCERT (National Cyber Emergency Response Team, Govt. of Pakistan)
  - *Introduction to Cybersecurity, Networking Basics, Packet Tracer* — Cisco
  - *AWS Networking Basics, Professional Security & Technical Specializations* — Coursera
  - *CompTIA Security+* — In Progress
- **Core Toolkit:** Python, LangChain, Linux, Git, Threat Infrastructure Modeling, Ollama

---

### 📫 Connect with Me

- **GitHub:** [@rubabiqbal45-hub](https://github.com/rubabiqbal45-hub)
- **Email:** rubabiqbal45@gmail.com
- **LinkedIn:** [ummerubab-iqbal](https://www.linkedin.com/in/ummerubab-iqbal/)

---

### 📊 GitHub Statistics

![Rubab's GitHub Stats](https://github-readme-stats.vercel.app/api?username=rubabiqbal45-hub&show_icons=true&theme=dark)

![GitHub Streak](https://streak-stats.demolab.com/?user=rubabiqbal45-hub&theme=dark)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=rubabiqbal45-hub&theme=dark&layout=compact)

---

![](https://komarev.com/ghpvc/?username=rubabiqbal45-hub&icon=0&color=9&label=Profile+views)
