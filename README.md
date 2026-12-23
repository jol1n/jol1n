<h1 align="center">Hi, I'm Jeff Collins 👋</h1>
<h3 align="center">Cybersecurity Generalist | Security Operations, AI Security &amp; GRC</h3>
<p align="center">
  Missouri Western State University · B.S. in Cybersecurity · Expected May 2027<br>
  St. Joseph, Missouri · Open to SOC Analyst and Security Analyst roles
</p>
<p align="center">
<img src="assets/skills/comptia-security-plus.svg" alt="CompTIA Security+" height="29">
<img src="assets/skills/comptia-itf-plus.svg" alt="CompTIA ITF+" height="29">
</p>

---

## 🚀 About Me

I'm a cybersecurity student who likes figuring out why an alert fired and what should happen next. In one of my projects, an AI model flagged a legitimate payment receipt as phishing. That got me thinking about how much authority an email agent should have when the model gets a decision wrong.

- 🛡️ **Security operations** · I write and tune detection rules for suspicious account activity and system changes.
- 🤖 **AI security** · I test what agents can access, which tools they can use and when they need human approval.
- 📋 **Governance, risk and compliance** · I use Python to organize audit evidence and flag gaps for review.
- 🎮 **Software development** · I’m building Offmeta, a daily gaming trivia game with seven questions and a scoring system that rewards uncommon answers.

## 💻 Tech Stack

### Security Operations & Networking

<img src="assets/skills/splunk.svg" alt="Splunk" height="29">
<img src="assets/skills/microsoft-sentinel.svg" alt="Microsoft Sentinel" height="29">
<img src="assets/skills/sysmon.svg" alt="Sysmon" height="29">
<img src="assets/skills/wireshark.svg" alt="Wireshark" height="29">
<img src="assets/skills/mitre-att-ck.svg" alt="MITRE ATT&amp;CK" height="29">

### AI Security & Testing

<img src="assets/skills/python.svg" alt="Python" height="29">
<img src="assets/skills/langchain.svg" alt="LangChain" height="29">
<img src="assets/skills/promptfoo.svg" alt="Promptfoo" height="29">
<img src="assets/skills/pytest.svg" alt="pytest" height="29">
<img src="assets/skills/owasp.svg" alt="OWASP" height="29">

### Governance, Risk & Identity

<img src="assets/skills/nist-csf-2-0.svg" alt="NIST CSF 2.0" height="29">
<img src="assets/skills/soc-2.svg" alt="SOC 2" height="29">
<img src="assets/skills/active-directory.svg" alt="Active Directory" height="29">
<img src="assets/skills/entra-id.svg" alt="Entra ID" height="29">

### Systems & Automation

<img src="assets/skills/linux.svg" alt="Linux" height="29">
<img src="assets/skills/windows.svg" alt="Windows" height="29">
<img src="assets/skills/docker.svg" alt="Docker" height="29">
<img src="assets/skills/powershell.svg" alt="PowerShell" height="29">
<img src="assets/skills/sql.svg" alt="SQL" height="29">
<img src="assets/skills/rest-apis.svg" alt="REST APIs" height="29">

---

## 🏆 Featured Projects

### 🤖 AI Agent Security Testing

**Tools** · Python · LangChain · pytest · Docker · OWASP

I tested a tool-using agent for prompt injection, sensitive data exposure and excessive permissions. In a separate email simulation, I checked whether the agent could act on a message outside its assignment or reuse an analyst's approval.

- **12 of 12 simulated requests** matched the expected decisions. The policy allowed four, held three for review and blocked five.
- The agent could open a ticket for the flagged receipt. Moving it out of the inbox required one-time approval.

---

### 🛡️ SIEM Detection and Alert Tuning

**Tools** · Splunk · Microsoft Sentinel · Sysmon · MITRE ATT&CK

I compared three ways to handle activity from a deployment account. Ignoring the account entirely hid a change to the local administrators group.

- In an **eight-event replay**, the broad exception missed three events that needed investigation.
- Limiting the exception to approved service installations removed two false alarms and kept **all five relevant alerts**.

---

### 🌐 Network Segmentation Lab

**Tools** · Cisco Packet Tracer · Wireshark · pfSense · VirtualBox

I divided a simulated network into VLANs, configured firewall rules and checked traffic in Wireshark. In the companion example, staff can reach the internal portal over HTTPS while guest devices stay isolated.

- An offline model matched **all eight expected connection decisions**.
- The checks covered both the source network and the destination port, including a staff connection over HTTP that the policy denied.

---

### 📋 AI-Assisted GRC Audit Preparation

**Tools** · Python · LangChain · REST APIs · NIST CSF 2.0 · SOC 2

I built a prototype to gather evidence for selected controls and prepare follow-up notes for a reviewer.

- A Python check flagged **three of five sample records** for follow-up. One document was missing, one was outdated and one had no date.
- The remaining records still needed a person to check coverage, exceptions and sign-off.

---

## 🔬 Research & Other Projects

### 📧 Generative AI Phishing Detection

**Independent study** · Python · OpenAI API · Fall 2026

I compared model predictions with an answer key for 10 phishing emails and 10 legitimate emails. The model missed two phishing emails disguised as an overdue invoice and a shared document. Its one false alarm was the receipt that inspired my agent security lab.

| Accuracy | Precision | Recall | F1 score |
|:---:|:---:|:---:|:---:|
| **85.00%** | **88.89%** | **80.00%** | **84.21%** |

The dataset contained 20 synthetic messages. One more missed phishing email would have lowered recall by ten percentage points.

### 📱 Mobile Forensics with Cellebrite

I used Cellebrite UFED Reader in a university lab to review an existing extraction. I compared timestamps, call direction and duration to distinguish the latest call attempt from the last answered call. I also reviewed message context and photo metadata.

### 🎮 Offmeta

I worked on answer matching and scoring for a JavaScript trivia game. Spelling suggestions appear after a player submits a guess, so hints don’t give away answers. A broad answer can earn credit without receiving the score reserved for a rare variant.

---

## 🎯 Current Focus

I’m looking for an entry-level SOC or security analyst role. I’m particularly interested in tuning detections for service accounts and deciding which actions an AI agent can safely take on its own.
