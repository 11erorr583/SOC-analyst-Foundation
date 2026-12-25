# Task 18. Capstone — Full Incident Investigation + Report

**SOC Analyst Internship — Week 6 | TechBiz Academy**

## Objective

Phishing, Sysmon, PowerShell, MITRE ATT&CK and incident reporting.

## Practical work

Investigated three alerts in the TryHackMe Phishing Unfolding scenario. Correlated email and endpoint evidence, documented verdicts and proposed remediation.

## Tools and platforms

TryHackMe SOC Simulator; Splunk; Sysmon; MITRE ATT&CK.

## Findings and learning outcomes

| Alert | Evidence | Assessment |
|---|---|---|
| 1000 | Inheritance lure requesting banking details; two domain-related email events | Phishing true positive |
| 1018 | Prize lure; three domain-related email events | Phishing true positive |
| 1024 | Network drive disconnection and suspicious PowerShell activity; 68 search results | Escalate suspected endpoint compromise |

Timeline (Dec 19, lab timestamps): 05:28 alert 1000; 05:57 alert 1018; 06:03 alert 1024. Timezone not independently established.

ATT&CK: T1059.001 PowerShell (observed); T1105 Ingress Tool Transfer (apparent attempt); T1572 Protocol Tunneling (suspected). Direct process correlation, successful remote connection, root cause and actual impact remain unconfirmed. Recommended preserving logs, isolating affected endpoints where justified, quarantining phishing emails and reviewing authentication activity. These are recommendations, not claims of executed remediation.

## Assessment

Internship grade: **10/10** (as recorded in the supplied assessment).

## Scope

Authorized training exercises only. Documentation is AI-assisted and based on the supplied task descriptions and available report evidence.
