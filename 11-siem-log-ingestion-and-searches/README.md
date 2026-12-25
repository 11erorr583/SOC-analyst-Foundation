# Task 11. Ingest Logs into SIEM + Basic Searches

**SOC Analyst Internship — Week 4 | TechBiz Academy**

## Objective

SIEM ingestion, log sources, basic searches and time filtering.

## Practical work

The internship assessment awarded full marks for log ingestion and basic SIEM searches. The exercise focused on importing sample logs, filtering failed authentication events, counting matches and narrowing the search time range.

## Tools and platforms

Splunk SPL; TryHackMe Introduction to SIEM.

## Findings and learning outcomes

Example SPL (adapt fields to the dataset):
```spl
index=windowslogs EventCode=4625 | stats count by src_ip
```
This is an illustrative query, not a recorded result.

## Assessment

Internship grade: **10/10** (as recorded in the supplied assessment).

## Scope

Authorized training exercises only. Documentation is AI-assisted and based on the supplied task descriptions and available report evidence.
