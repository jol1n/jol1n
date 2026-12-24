<h1 align="center">Hi, I'm Jeff Collins 👋</h1>
<h3 align="center">Cybersecurity Generalist | Security & Network Operations, AI Security &amp; GRC</h3>
<p align="center">
  pfSense · Wazuh · Security Onion · Wireshark · Splunk · Microsoft Sentinel<br>
  Missouri Western State University · B.S. in Cybersecurity · Expected May 2027
</p>
<p align="center">
<img src="assets/skills/comptia-security-plus.svg" alt="CompTIA Security+" height="29">
<img src="assets/skills/comptia-itf-plus.svg" alt="CompTIA ITF+" height="29">
</p>

---

## 🚀 About Me

I’m pursuing a B.S. in Cybersecurity at Missouri Western State University. My strongest areas are networking and security operations. I apply what I learn in the classroom to a network I manage at home.

My other projects explore AI agent permissions and the role of evidence in governance, risk, and compliance (GRC).

📍 Based in **Kansas City, Missouri** with full work rights.

### 💡 What Makes My Profile Different

- 🧪 **Hands-on labs at Missouri Western State University** · I’ve used Wireshark to inspect traffic between VLANs and Cellebrite UFED Reader to interpret call logs, messages, and image metadata.
- 🔎 **Independent research** · In my phishing study, a model correctly classified 17 of 20 synthetic emails. One of its mistakes was flagging a legitimate payment receipt.
- 🤖 **AI agent security** · I used that false alarm to explore when an email agent should ask for human approval. In my simulation, the agent could open a ticket, but it needed an analyst’s approval to quarantine the receipt.

---

## 💻 Tech Stack

### Network Security & Monitoring

<a href="https://securityonionsolutions.com/software/"><img src="assets/skills/security-onion.svg" alt="Security Onion" height="29"></a>
<a href="https://www.pfsense.org/"><img src="assets/skills/pfsense.svg" alt="pfSense" height="29"></a>
<a href="https://www.wireshark.org/"><img src="assets/skills/wireshark.svg" alt="Wireshark" height="29"></a>

### SIEM & Log Analysis

<a href="https://wazuh.com/"><img src="assets/skills/wazuh.svg" alt="Wazuh" height="29"></a>
<a href="https://www.splunk.com/"><img src="assets/skills/splunk.svg" alt="Splunk" height="29"></a>
<a href="https://www.microsoft.com/en-us/security/business/siem-and-xdr/microsoft-sentinel-siem"><img src="assets/skills/microsoft-sentinel.svg" alt="Microsoft Sentinel" height="29"></a>
<a href="https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon"><img src="assets/skills/sysmon.svg" alt="Sysmon" height="29"></a>
<a href="https://attack.mitre.org/"><img src="assets/skills/mitre-att-ck.svg" alt="MITRE ATT&amp;CK" height="29"></a>

### Systems & Scripting

<a href="https://www.python.org/"><img src="assets/skills/python.svg" alt="Python" height="29"></a>
<a href="https://www.kernel.org/"><img src="assets/skills/linux.svg" alt="Linux" height="29"></a>
<a href="https://www.microsoft.com/en-us/windows/"><img src="assets/skills/windows.svg" alt="Windows" height="29"></a>
<a href="https://learn.microsoft.com/en-us/powershell/"><img src="assets/skills/powershell.svg" alt="PowerShell" height="29"></a>
<a href="https://www.iso.org/standard/76583.html"><img src="assets/skills/sql.svg" alt="SQL" height="29"></a>

### AI Security & Development Tools

Tools and resources I’m exploring through coursework and personal projects.

<a href="https://www.langchain.com/langchain"><img src="assets/skills/langchain.svg" alt="LangChain" height="29"></a>
<a href="https://www.promptfoo.dev/"><img src="assets/skills/promptfoo.svg" alt="Promptfoo" height="29"></a>
<a href="https://docs.pytest.org/en/stable/"><img src="assets/skills/pytest.svg" alt="pytest" height="29"></a>
<a href="https://www.docker.com/"><img src="assets/skills/docker.svg" alt="Docker" height="29"></a>
<a href="https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm"><img src="assets/skills/rest-apis.svg" alt="REST APIs" height="29"></a>
<a href="https://owasp.org/"><img src="assets/skills/owasp.svg" alt="OWASP" height="29"></a>

### Governance, Risk & Identity

Introductory familiarity through coursework and labs.

<a href="https://www.nist.gov/cyberframework"><img src="assets/skills/nist-csf-2-0.svg" alt="NIST CSF 2.0" height="29"></a>
<a href="https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services"><img src="assets/skills/soc-2.svg" alt="SOC 2" height="29"></a>
<a href="https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id"><img src="assets/skills/entra-id.svg" alt="Entra ID" height="29"></a>

---

## 🏆 Featured Projects

### 🏠 Personal Network Security & Monitoring
**pfSense · Wazuh · Syslog · Security Onion** · *Ongoing*

I use pfSense as my primary router and firewall to manage traffic between network segments. I forward firewall, DHCP, VPN, and system logs to Wazuh over Syslog. I use the Wazuh dashboard to investigate alerts and Security Onion to review related network traffic.

---

### 🌐 Network Segmentation Lab
**pfSense · Wireshark · VLANs**

I separated staff, guest, and administrator traffic in a lab network and checked the firewall rules with Wireshark. In a separate Python model, **all eight connection checks** matched the intended policy. Staff could reach the portal over HTTPS, while guests could not.

---

### 🛡️ SIEM Alert Tuning Lab
**Python · Windows events · SPL and KQL examples**

I compared three alert rules using eight synthetic Windows events. Ignoring a deployment account hid three events worth investigating. Limiting the exception to approved installations by that account removed two false alarms and kept **all five relevant alerts** in the Python replay.

---

### 🤖 AI Agent Permissions Lab
**Python · Access control · Regression tests**

I tested **12 scripted requests** against an email agent’s permission rules. The policy blocked attempts to access an unrelated message and sent requests with a reused approval back for review.

---

### 📋 GRC Evidence Review Lab
**Python · Evidence tracking · Audit preparation**

I used Python to flag **three of five fictional records** for follow-up. One lacked documentation, one was out of date, and one had no date. A reviewer would still need to determine whether the controls worked.

---

## 🎯 Current Focus

I’m refining my approach to network monitoring and alert triage. I focus on identifying unusual traffic patterns, verifying alerts against firewall logs, and documenting the evidence behind each investigation.

<p align="center"><strong>Open to internships and entry-level roles in network security, security operations, GRC, and AI security</strong></p>
