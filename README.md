![Jeff Collins | Cybersecurity Generalist | Security operations, AI security and GRC](assets/cover.svg)

[Security projects](#security-projects) · [Research and other projects](#research-and-other-projects) · [Technical skills](#technical-skills) · [Education and certifications](#education-and-certifications)

## About me

I'm Jeff, a cybersecurity student at **Missouri Western State University** graduating in May 2027. I hold **CompTIA Security+** and am looking for entry-level SOC and security analyst roles.

In my [phishing study](https://github.com/jol1n/ai-phishing-study), a model flagged a legitimate payment receipt. I used that false alarm to test whether an email agent could quarantine a message without an analyst’s approval.

## Security projects

### [AI Agent Security Testing](https://github.com/jol1n/ai-agent-security)

> Python · LangChain · pytest · Docker · OWASP

I tested a LangChain agent for prompt injection, data exposure and unauthorized tool use. In the offline email simulation, **all 12 requests matched the expected policy decisions**. Quarantining the legitimate receipt required an analyst's approval.

[Review the policy](https://github.com/jol1n/ai-agent-security/blob/main/policy.py) · [Inspect 12 decisions](https://github.com/jol1n/ai-agent-security/blob/main/results/decisions.csv)

### [SIEM Detection and Alert Tuning Lab](https://github.com/jol1n/siem-alert-tuning)

> Splunk · Microsoft Sentinel · Sysmon · MITRE ATT&CK

I compared three ways to flag Windows account and service changes. Ignoring a deployment account hid three events that needed review. A narrower exception kept **all five relevant alerts** and removed two false alarms in an eight-event simulation.

[Compare SPL and KQL](https://github.com/jol1n/siem-alert-tuning/blob/main/queries.md) · [View replay results](https://github.com/jol1n/siem-alert-tuning/blob/main/results.txt)

### [Network Segmentation Lab](https://github.com/jol1n/network-segmentation)

> Cisco Packet Tracer · Wireshark · pfSense · VirtualBox

I separated network traffic with VLANs and firewall rules, then checked connectivity in Wireshark. The companion model shows **eight connection tests**, including why staff can reach an internal portal over HTTPS while guests cannot.

[View the network diagram](https://github.com/jol1n/network-segmentation#network-design) · [Check the traffic rules](https://github.com/jol1n/network-segmentation/blob/main/checks.csv)

### [AI-Assisted GRC Audit Preparation](https://github.com/jol1n/grc-evidence-review)

> Python · LangChain · REST APIs · NIST CSF 2.0 · SOC 2

I built a prototype to help collect audit evidence for human review. In a five-record example, **three items needed follow-up**. One document was missing, one was outdated and one had no date.

[Inspect the evidence register](https://github.com/jol1n/grc-evidence-review/blob/main/evidence.csv) · [View the review queue](https://github.com/jol1n/grc-evidence-review/blob/main/review_queue.csv)

## Research and other projects

| Project | Focus | Selected work |
| --- | --- | --- |
| [Generative AI Phishing Detection](https://github.com/jol1n/ai-phishing-study) | Independent study | **17 of 20** synthetic emails classified correctly. [Review the three errors](https://github.com/jol1n/ai-phishing-study#error-analysis). |
| [Mobile Forensics](https://github.com/jol1n/cellebrite-lab) | Cellebrite UFED Reader | Interpret a call timeline and distinguish a missed call from an answered one. [Read a fictional case note](https://github.com/jol1n/cellebrite-lab/blob/main/example.md). |
| [Offmeta](https://github.com/jol1n/offmeta-case-study) | JavaScript and product design | Handle spelling, aliases and partial answers in a daily trivia game. [See the scoring checklist](https://github.com/jol1n/offmeta-case-study/blob/main/acceptance.md). |

## Technical skills

| Area | Skills and tools |
| --- | --- |
| Security operations | Splunk, Microsoft Sentinel, log analysis, incident response, MITRE ATT&CK |
| AI and agent security | LangChain, Promptfoo, prompt injection testing, data leakage testing, LLM evaluation |
| Governance, risk and compliance | NIST CSF 2.0, SOC 2, risk assessment, gap analysis, control testing |
| Identity and access | Active Directory, Microsoft Entra ID, least privilege, single sign-on |
| Systems and networking | Windows, Linux, TCP/IP, DNS, DHCP, Wireshark, Docker |
| Programming and automation | Python, PowerShell, SQL, C++, GitHub Actions, REST APIs |
| GRC tools (introductory) | Excel, ServiceNow IRM, Power BI |

## Education and certifications

**Missouri Western State University** · B.S. in Cybersecurity · Expected May 2027  
**Certifications** · CompTIA Security+ · CompTIA IT Fundamentals (ITF+)
