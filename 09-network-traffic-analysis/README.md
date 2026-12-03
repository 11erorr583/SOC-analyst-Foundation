# Task 09 — Network Traffic Analysis

**Report date:** November 28, 2026

## Objectives
Capture network traffic with Wireshark, practice display filters, inspect HTTP requests and understand suspicious traffic indicators.

## Practical environment
Kali Linux in Oracle VirtualBox, Wireshark and TryHackMe.

## Observations
The capture screenshot on page 3 shows TCP and TLS 1.3 traffic and an ARP request on eth0. Page 4 shows an HTTP GET request to `/success.txt?ipv4` and an HTTP 200 OK response over TCP port 80.

## Display filters

| Filter | Purpose | Evidence |
|---|---|---|
| `http` | Show HTTP packets | Demonstrated |
| `dns` | Show DNS traffic | Listed in assignment; separate capture not shown |
| `ip.addr == 10.0.2.15` | Show traffic involving the example VM address | Example filter; separate demonstration not shown |

## Security relevance
Unencrypted HTTP may expose sensitive information, including credentials. The report does not demonstrate an actual plaintext password capture. DNS tunneling can be used to conceal command-and-control traffic; unusual DNS patterns warrant investigation, not automatic attribution.

## TryHackMe evidence
The report shows two interactive traffic-analysis challenge results and a correct answer about DNS tunneling in Network Traffic Basics. The original PDF is not included in this commit.

## Learning outcomes
Recognize common network protocols, isolate HTTP traffic, inspect packet metadata and identify potential security monitoring leads.

## Responsible use
Capture only traffic you are authorized to inspect.
