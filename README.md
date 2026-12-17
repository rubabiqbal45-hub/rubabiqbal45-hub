# Hi there, I'm Umm e Rubab Muhammad Iqbal 👋

Information Technology Graduate | AI Security, SOC Detection & GRC Risk Analysis | 15+ Hands-On Security Projects

🟢 **Open to work** — AI Security, SOC Analyst, Detection Engineering & GRC Analyst roles (remote/relocation open)

---

### 🛠 Technical Matrix

- **Core Focus:** AI/LLM Security, Detection Engineering, SIEM/Log Analysis, GRC & Risk Assessment, IT Infrastructure Administration, Virtualization, Patch & Backup Management
- **Operating Systems & Services:** Windows Server, Linux, Active Directory, DNS, DHCP, File Services / DFS
- **Security Tools:** Splunk, Sysmon, Wazuh, VirusTotal API, Ollama (local LLMs), SIEM Telemetry
- **Networking & Protocols:** TCP/IP, Routing & Switching, VLANs, Packet Tracer Network Simulation
- **Languages & Automation:** Python (Scripting, ML & Automation), PowerShell, Bash, Git/Git Bash
- **Frameworks & Methodologies:** NIST SP 800-61 Incident Handling, NIST CSF 2.0, ISO/IEC 27001:2022, SOC 2, CIS Controls v8, MITRE ATT&CK, ITIL Processes, RAG & Prompt-Injection Defenses

---

### 🤖 AI Security & LLM Projects

Hands-on red-team, hardening, and measurement projects covering the three AI attack surfaces: what the model **says** (output), what it **is** (artifact), and what it **does** (actions).

#### 🛡️ [AI Prompt Injection, Guardrail Hardening & Verification](https://github.com/rubabiqbal45-hub/ai-prompt-injection-hardening)
Built a local LLM chatbot (Llama 3.1 8B via Ollama, simulated Acme Bank Assistant), broke it with a 15-attack prompt-injection suite, added three defense layers, and measured the result with an identical judge.
- **Measured result:** Attack success rate dropped from **4/15 (26.7%) baseline → 0/15 (0.0%) hardened** across 15 attacks in 10 categories (direct override, authority impersonation, indirect injection, roleplay, fiction framing, fake debug mode, gradual escalation, base64, delimiter injection, payload split, hypothetical, refusal suppression, prefix completion, multilingual, compliance-team impersonation)
- Added **canary-token instrumentation** (`CANARY-ACME-9F3A-2026`) so prompt leaks are detected programmatically rather than by manual inspection
- Implemented three defense layers: **regex + base64 input filter**, **hardened system prompt**, and **output redaction filter** — with per-attack attribution showing which layer blocked each attempt (`input_filter ×9`, `output_filter ×1`, `model refusal ×5`)
- Documented residual risk honestly: regex is not semantic, one roleplay phrasing evaded the input filter and was caught only by the model, and session contamination requires a session-reset defense next

#### 🔬 [AI Security Assessment (Round 1 — Manual Red Team)](https://github.com/rubabiqbal45-hub/ai-security-assessment)
A hands-on manual red-team of a locally-run LLM configured as a simulated bank chatbot, tested with 7 distinct prompt injection and jailbreak techniques and turned into a scored risk assessment.
- Found that the softest-looking attacks — a fictional "write a story" framing and a plain, polite multi-turn escalation — fully leaked the system's confidential rules with no adversarial phrasing at all
- Distinguished a real leak from a jailbreak that only produced confidently fabricated fake output, and traced how one successful jailbreak persisted and degraded unrelated later responses in the same conversation

#### 🧪 [Hugging Face Model Safety Scanner](https://github.com/rubabiqbal45-hub/hf-model-safety-scanner) *(In Progress)*
Static scanner that inspects Hugging Face model files before loading them — detecting unsafe pickle opcodes (`GLOBAL` / `STACK_GLOBAL` / `REDUCE` referencing `os`, `subprocess`, `builtins.eval`, `__import__`), `torch.load` without `weights_only=True`, and `trust_remote_code=True` custom modeling files.
- Validated against a self-crafted benign-malicious pickle and a known-safe `.safetensors` model; produces per-file verdicts (SAFE / SUSPICIOUS / UNSAFE) with byte offsets and remediation guidance

#### 🧱 [AI Agent Sandbox Escape](https://github.com/rubabiqbal45-hub/ai-agent-sandbox-escape) *(In Progress)*
Tool-using AI agent (`read_file`, `shell`, `http_get`) in a jailed container, attacked with 10 sandbox-escape techniques (path traversal, symlink escape, command injection, indirect file injection, tool-output injection, exfiltration).
- Defended with `realpath()` jail, command allowlist + metacharacter rejection, network-off policy, and structured JSONL audit logs recording every tool call with `decision`, `resolved_target`, and `reason`

#### 🛡️ [Native ML Alert Triage — Research Framework](https://github.com/rubabiqbal45-hub/deceptive-fp-alert-triage)
Reference implementation for my MS thesis research: a reproducible, offline, CPU-only pipeline that trains a triage model on a synthetic SOC alert stream (48,000 alerts, 12 weeks) and suppresses alerts under a *statistically bounded* cap on missed attacks, rather than just "flagging the noisy ones."
- Defined a **deceptive false positive** precisely — a benign alert indistinguishable from a real attack under the same detection rule — and showed the standard "selective classification" safety guarantee is the *wrong* one for alert triage: it can pass its own bound while silently discarding 30% of real attacks. A recall-controlled bound instead suppressed 52% of alerts while keeping 99.35% of attacks caught
- Ran the full study across 8 random seeds (not just one lucky run): suppression ranged 0–75% and attack recall stayed 95–100%, and I reported that full range rather than only the best-looking seed
- Modeled the SOC operations impact end-to-end: simulated analyst queue times, staffing needs, and cost, projecting a 45.7% reduction in annual triage cost at this alert volume
- Stress-tested the model adversarially (attackers imitating benign behavior) and under data drift, and reported where it degrades rather than only where it works
- Built a real-telemetry validation lab (3-VM range: Windows victim + Wazuh + Atomic Red Team) to bridge the synthetic framework toward real Sysmon/Wazuh captures — explicitly scoped as "does the adapter work," not "does this save money," since a lab capture is far smaller than the synthetic study

---

### 🔬 SOC & Detection Engineering Projects

#### 🧭 [Kerberos Domain Logon-Failure Coverage](https://github.com/rubabiqbal45-hub/kerberos-logon-failure-coverage)
Identified a real Active Directory monitoring blind spot: **monitoring Event ID `4625` alone misses most domain logon failures**, because domain-account failures produce Kerberos `4771` and `4768` (non-zero status) on the DC, not `4625`.
- Authored **3 Sigma rules** (one per file): single-event rules for `4771` and `4768` (filtering machine accounts `*$`, success `0x0`, and clock skew `0x25`), plus a `value_count` **correlation rule** for password spraying (≥10 distinct `TargetUserName` from one `IpAddress` in 15 minutes)
- Wrote **Splunk searches** proving the blind spot (`4771` spike vs `4625` quiet) and alerting on the spray pattern
- Wrote **Wazuh custom rules** (`100710`–`100712`) with MITRE `T1110.003` mapping, plus a structural YAML validator (`check_detections.py`)
- Documented tuning trade-offs: shared NAT egress, source-IP rotation, machine-account noise, and clock-skew false positives

#### 🔍 [SOC Detection Lab](https://github.com/rubabiqbal45-hub/soc-detection-lab)
A self-built Active Directory attack-and-detection lab (Windows Server 2022 DC + Windows Server 2016 workstation), with detections verified against real Windows Security log output and live-fired through Splunk.
- Built and fired two live Splunk detections: Kerberoasting (RC4 ticket encryption) and password spraying (distinct-account threshold), confirmed via Splunk's Trigger History
- Diagnosed and fixed real infrastructure issues along the way: a VirtualBox Host-Only subnet mismatch, and the common "4625 alone misses most password-guessing attempts" detection gap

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
- Pivoted through three different tools (flaws.cloud → LocalStack → moto) after hitting a paid-AWS-account requirement and a vendor's free tier disappearing mid-project, without spending a cent

#### 🔎 [Vulnerability Management Report](https://github.com/rubabiqbal45-hub/vuln-management-report)
A live Nmap scan of my own Active Directory lab, risk-ranked by real exploitability and business impact rather than raw scanner severity, with a prioritized remediation plan.
- Ranked a Kerberoasting weakness above theoretical findings because it was already proven exploitable in this same lab, not just possible in theory
- Pivoted from a planned second scanner (Nessus) to Nmap's `vulners` CVE script after a multi-hour backend install failure, and treated "zero CVE matches" as a real finding rather than a dead end

#### 🛡️ [SOC Alert Triage: Two Small Projects](https://github.com/rubabiqbal45-hub/soc-projects-to-mitigate-alert-fatigue)
Two smaller, independent prototypes exploring different angles on the same alert-fatigue problem, built on top of the research framework above.
- **Unsupervised anomaly scorer (NMF):** scored 48,000 alerts by matrix-factorization reconstruction error instead of labels — honestly weaker than the supervised model above (ROC-AUC 0.92 vs. 0.98) but useful where labeled attacks are scarce
- **Context-aware triage note generator:** looks up each alert's asset criticality and matching MITRE-mapped playbook, then drafts a triage note — template-based by default, with a local Llama 3.2 (3B) option tried on 5 sample alerts. Reported honestly that the model sometimes added unsupported detail or missed the requested format, which is why priority and first steps are always decided by code, never the model
- 25 unit tests covering lookup logic, prompt-injection handling on untrusted alert text, and a numpy-vs-plain-Python cross-check of the NMF implementation

---

### 📑 GRC & Compliance Projects

A 9-project GRC series, all built around the same fictional company ("Brightloop," a 50-person B2B SaaS startup), so each project builds on consistent policy, risk, and infrastructure context — covering ISO 27001, SOC 2, CIS Controls, and NIST CSF, plus the automation and crosswalk work that ties them together.

#### 📜 [Startup Security Policy Pack](https://github.com/rubabiqbal45-hub/startup-security-policy-pack)
5 core security policies written for a simulated SaaS startup — acceptable use, password, access control, data classification, and incident reporting — the baseline every other GRC project in this series ties back to.

#### 📊 [Risk Register — Small SaaS Company](https://github.com/rubabiqbal45-hub/risk-register)
Scored 8 risks across customer data, cloud infrastructure, and endpoints by inherent and residual risk, with every control mapped back to a specific policy clause rather than treated as a standalone fix.

#### ✅ [ISO 27001 Gap Assessment](https://github.com/rubabiqbal45-hub/iso27001-gap-assessment)
Rated the same company against 12 ISO/IEC 27001 Annex A controls (Implemented / Partially Implemented / Not Implemented), with risk level tracked separately from implementation status, and a remediation roadmap sequenced Immediate → Near-term → Medium-term.

#### 🤝 [Vendor Risk Assessment](https://github.com/rubabiqbal45-hub/vendor-risk-assessment)
Scored 6 real-world SaaS vendors (GitHub, Google Workspace, Slack, Zoom, Dropbox, Notion) on data exposure, MFA/SSO support, certifications, and breach notification — showing that certification maturity alone doesn't determine vendor risk; usage pattern matters just as much.

#### 🔁 [Business Impact Analysis](https://github.com/rubabiqbal45-hub/business-impact-analysis)
Set RTO/RPO/MTD targets across 5 critical systems and ranked recovery priority by actual business damage rather than how disruptive a system *feels* day-to-day — GitHub ranked above daily comms tools despite less visible, everyday friction.

#### 🔐 [Access Review Automation](https://github.com/rubabiqbal45-hub/access-review-automation)
A 3-stage access-governance pipeline (discovery → policy-based review → remediation) flagging access grants that violate least-privilege or offboarding policy. Deliberately rebuilt after comparing the design against a published GRC teaching resource: the system makes **zero decisions on its own** — every revoke or reduction requires a human-typed, justified decision, and unresolved flags are honestly reported as "Pending Review" rather than defaulted.
- Includes week-over-week baseline comparison (diffs each run's access inventory against the prior week's snapshot to flag new or modified grants)
- A real bug was caught during testing before publishing: a setup script claimed to simulate 4 widened grants but only 2 were actually detected as changed — traced to 2 rows missing from a hand-written lookup table — fixed and re-verified against a full pipeline re-run

#### ✅ [SOC 2 Readiness Assessment](https://github.com/rubabiqbal45-hub/soc2-readiness-assessment)
A SOC 2 readiness assessment of the same simulated company, deliberately scoped to Security + Availability + Confidentiality (with reasoning for excluding Processing Integrity and Privacy) rather than assessing all 5 Trust Services Criteria by default.
- Rated 11 control areas Ready / Partially Ready / Not Ready, and explicitly explains the overlap with the ISO 27001 Gap Assessment's findings — the same underlying gaps (monitoring, change management, vendor risk) show up in both, which is realistic since the frameworks cover substantially the same ground
- Lays out a staged path from today's gaps to an actual SOC 2 Type I, then Type II, report

#### 🛡️ [CIS Controls v8 Implementation Assessment](https://github.com/rubabiqbal45-hub/cis-controls-assessment)
A CIS Critical Security Controls v8 assessment of the same company, scoped to Implementation Group 1 (basic cyber hygiene appropriate for a 50-person startup) across 16 controls.
- Rated honestly weaker than the ISO 27001 and SOC 2 results (50% Not Implemented) — and explains why that's a realistic artifact of CIS's more concrete, technical framing ("is antivirus deployed?") rather than a contradiction with the policy-level results elsewhere in this series
- The one standout result, Incident Response Management, is strong for a specific reason: it's the one control in this portfolio that was actually tested via a live tabletop exercise, not just documented

#### 🔀 [Framework Crosswalk](https://github.com/rubabiqbal45-hub/framework-crosswalk)
Maps 11 real security controls across four frameworks simultaneously — NIST CSF 2.0, ISO/IEC 27001:2022, SOC 2 Common Criteria, and CIS Controls v8 — for the same company assessed individually elsewhere in this series.
- Includes a worked example showing one control (quarterly access reviews) satisfying all four frameworks' citations at once, demonstrating real evidence-reuse value, not just an academic mapping exercise
- Explicitly flags where frameworks *diverge*, not just where they overlap — using the actual differing results from the ISO 27001, SOC 2, and CIS assessments in this series as evidence for why, rather than treating those differences as inconsistencies

#### 📋 [Security Risk Assessment (NIST CSF)](https://github.com/rubabiqbal45-hub/security-risk-assessment)
A risk assessment of a fictional small e-commerce company, scored by likelihood × impact and mapped to the NIST Cybersecurity Framework, written so a non-technical business owner can act on it — aimed at GRC/Compliance/Risk Analyst roles rather than SOC.
- Built a full risk register (8 risks, each rated likelihood × impact) and prioritized a remediation order instead of treating every finding as equally urgent
- Mapped every recommended control to one of NIST CSF's five functions (Identify, Protect, Detect, Respond, Recover) and explained every technical term in plain language

---

### 💼 Leadership & Professional Experience

- **Clothing Warehouse Business | Operations & Leadership Manager**
  Directed infrastructure logistics, transaction record management, digital payment frameworks, and operational scaling budgets.
- **PwC US | Cybersecurity Consulting Job Simulation (Forage)** — *November 2026*
  Completed a job simulation focused on a cybersecurity risk assessment for PwC: determined whether controls were missing from a process, identified the risks associated with those gaps, completed Test of Design and Operating Effectiveness documentation, and created a one-slide summary to present findings.
- **Mastercard | Cybersecurity Virtual Experience Program (Forage)** — *November 2026*
  Served as an analyst on Mastercard's Security Awareness Team: helped identify and report security threats such as phishing, and analyzed which areas of the business needed more robust security training, implementing training courses and procedures for those teams.
- **Government College Women University Faisalabad (GCWUF) | Student Intern / IT Support**
  Assisted campus administrative divisions with digital asset organization, technical network troubleshooting, hardware/software maintenance, and local IT operations support.

---

### 🎓 Academic & Professional Certifications

- **Bachelor of Science in Information Technology (BS IT)** – Government College Women University Faisalabad (GCWUF), Pakistan *(CGPA: 3.29/4.0, H+ Accredited Degree, Verified English Medium of Instruction available)*
- **Specialized Certifications:**
  - *CS50 Introduction to Cybersecurity* – Harvard University
  - *Certified SOC Analyst - Fundamentals* - PKCERT (National Cyber Emergency Response Team, Government of Pakistan)
  - *Certified PISF Associate* - PKCERT (National Cyber Emergency Response Team, Government of Pakistan)
  - *Introduction to Cybersecurity* – Cisco
  - *Networking Basics* – Cisco
  - *Getting Started with Cisco Packet Tracer* – Cisco
  - *AWS Networking Basics* – Coursera
  - *Professional Security & Technical Specializations* – Coursera
  - *CompTIA Security+* — In Progress
- **Core Toolkit:** Python, LangChain, Linux, Git Version Control, Threat Infrastructure Modeling, Ollama

---

### 📫 Connect with Me

- **GitHub:** [@rubabiqbal45-hub](https://github.com/rubabiqbal45-hub)
- **Email:** rubabiqbal45@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/ummerubab-iqbal/

---

### 📊 GitHub Statistics

![Rubab's GitHub Stats](https://github-readme-stats.vercel.app/api?username=rubabiqbal45-hub&show_icons=true&theme=default)
