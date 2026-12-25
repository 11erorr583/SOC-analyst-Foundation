# Task 10 — Introduction to SIEM and Wazuh Cloud

**Training task:** What is SIEM — Install Splunk (or Wazuh)  
**Learner:** Zubia Batool  
**Date recorded in original report:** 6 December 2026  
**Status:** Theory and TryHackMe practice documented; Wazuh Cloud console accessed; working SIEM dashboard and log ingestion **not yet verified**.

## Objective

Understand how Security Information and Event Management (SIEM) tools collect, normalize, correlate and analyze security logs, generate alerts, and present dashboards. Practice the free TryHackMe [Introduction to SIEM](https://tryhackme.com/room/introtosiem) room and document a SIEM lab setup.

## What a SIEM does

A SIEM combines security data from endpoints, servers, firewalls and applications in one searchable place. It ingests and parses logs, correlates related events, applies detection rules, produces alerts, and provides dashboards for investigation.

### Three benefits

1. **Central visibility:** Analysts can investigate logs from multiple systems without switching among each device.
2. **Faster detection and triage:** Correlation rules flag suspicious patterns such as repeated failed logins followed by success.
3. **Investigation and reporting:** Searchable historical events, dashboards and retained logs support incident timelines and audits.

### Key concepts

| Term | Meaning | Example |
| --- | --- | --- |
| SIM | Historical log storage, search and reporting | Keeping authentication and firewall logs for review |
| SEM | Real-time event monitoring and alerts | Alerting on a brute-force pattern |
| Log ingestion | Collecting logs from data sources | Wazuh agent or syslog forwarding events |
| Parsing / normalization | Extracting consistent fields from different log formats | Standardizing source IP fields |
| Event | A recorded system action | Windows Event ID 4625 (failed login) |
| Alert | Detection rule output requiring review | Many failed logins in a short window |
| Incident | A confirmed security issue after investigation | Malicious login confirmed with supporting evidence |
| Correlation | Combining related events to find an attack pattern | Failed logins, successful login and suspicious execution |
| Threat intelligence | Comparing observables with known indicators | Matching a domain to a threat feed |
| MITRE ATT&CK | A framework for describing adversary behavior | T1059: Command and Scripting Interpreter |

## Day 1 — Learn and perform

1. Complete the [TryHackMe Introduction to SIEM](https://tryhackme.com/room/introtosiem) room and capture proof of completion.
2. Select a free lab option: Splunk Free (self-managed) or Wazuh (self-managed). The original report instead chose **Wazuh Cloud** because local disk space was limited.
3. Access the SIEM console and, where possible, create a test environment and connect an authorized test endpoint or sample log source.
4. Confirm actual events appear in the dashboard. Record log source, timestamps, example event and any detection/alert tested.
5. Take screenshots of the authenticated dashboard and relevant events, removing secrets, tokens, private IPs and personal data as appropriate.

**Important distinction:** The Wazuh Cloud welcome screen in the submitted report supports console access, **not** proof that an environment was created, an agent connected, logs were ingested, or alerts worked. Wazuh Cloud pricing/trial availability can differ from a permanently free self-hosted Wazuh deployment. Do not assume it fulfills the free installation requirement.

## Day 2 — Report and submit

The original 5-page PDF (*task10.pdf*) includes:

- TryHackMe Introduction to SIEM screenshots showing correct answers and lab questions (pp. 1–3);
- a Wazuh Cloud welcome/overview screenshot and an explanation of the local storage constraint (p. 3);
- a comparative SIEM terminology table covering SIM, SEM, ingestion, indexing, correlation, alerts, anomaly detection and MITRE ATT&CK (pp. 4–5).

**Evidence limitations:** The screenshots do not clearly establish a completed TryHackMe room badge, or a configured operational SIEM dashboard processing logs. The report's heading says “Splunk Installation Steps,” although the described action is Wazuh Cloud access rather than Splunk installation.

### Acceptance checklist

- [x] Describe SIEM responsibilities and core terminology.
- [x] Record TryHackMe practice screenshots.
- [x] Document reason for choosing Wazuh Cloud and show its welcome page.
- [ ] Attach unmistakable TryHackMe room **completion** proof.
- [ ] Verify an operational SIEM environment and authenticated dashboard.
- [ ] Show ingested sample logs or a test agent and one meaningful query/detection.
- [ ] Add a final dashboard screenshot with sensitive details redacted.
- [ ] Confirm the task card's actual deadline and submit before 10:00 PM.

## Assessment rubric (maximum 10 points)

| Criterion | Maximum |
| --- | ---: |
| TryHackMe room completion with evidence | 3 |
| Clear formatting and report quality | 2 |
| Hands-on practical work and depth | 5 |

These are rubric weights, **not** points awarded. Submission deadline must be verified from the task card.

## Resources

- [TryHackMe — Introduction to SIEM](https://tryhackme.com/room/introtosiem)
- [Wazuh documentation](https://documentation.wazuh.com/current/)
- [Splunk free trial / downloads](https://www.splunk.com/en_us/download.html)
- Suggested YouTube searches: “Installing & Setting Up a SIEM | Splunk Tutorial for Beginners”; “what is SIEM explained beginners”.

## Evidence and next action

The source report is attached to the conversation; upload its original PDF into this folder separately if you want to preserve the full screenshots in GitHub. This README is an evidence-based companion, not a claim that all practical requirements have been completed.

**Next action:** Launch an authorized self-hosted lab or Wazuh Cloud trial, ingest a harmless sample log, capture the working dashboard and completion badge, and then update this task with verified proof.
