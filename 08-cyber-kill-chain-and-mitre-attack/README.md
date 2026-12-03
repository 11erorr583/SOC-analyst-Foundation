# Task 08 — Cyber Kill Chain and MITRE ATT&CK

**Report date:** November 27, 2026

## Objectives
Study the seven Cyber Kill Chain stages, explore MITRE ATT&CK tactics and T1110 Brute Force, and map a historical attack.

## Cyber Kill Chain

| Stage | Meaning |
|---|---|
| Reconnaissance | Gather target information. |
| Weaponization | Prepare malicious payloads. |
| Delivery | Transfer the payload to the target. |
| Exploitation | Trigger malicious execution or exploit a weakness. |
| Installation | Establish a foothold. |
| Command and Control | Communicate with compromised systems. |
| Actions on Objectives | Pursue the intended outcome. |

## MITRE ATT&CK
Reviewed Enterprise, Mobile and ICS tactics and [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) under Credential Access. Repeated authentication failures are a potential detection indicator.

## SolarWinds case study
The report maps the supply-chain compromise to reconnaissance, SUNBURST weaponization, trusted update delivery, execution, additional footholds, command and control, and data theft. This is an educational mapping, not an independent incident investigation.

## Practical evidence
The source report includes TryHackMe Cyber Kill Chain and MITRE room screenshots and ATT&CK reference screenshots. The original PDF is not included in this commit.

## Learning outcomes
Distinguish attack stages from adversary tactics and techniques and relate them to defensive monitoring.
