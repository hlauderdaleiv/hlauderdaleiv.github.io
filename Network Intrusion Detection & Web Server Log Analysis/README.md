# Network Intrusion Detection & Web Server Log Analysis

## Overview

This project demonstrates a simulated network attack followed by defensive investigation and log analysis.

The lab uses two Linux systems: an attacker system and a victim web server. Network reconnaissance and web server scanning tools are used from the attacker system to generate realistic security events. The investigation then switches to the victim system to identify evidence of the scanning activity within system and web server logs.

The project demonstrates the relationship between offensive security techniques and defensive detection.

## Lab Environment

| Component        | Details                           |
| ---------------- | --------------------------------- |
| Attacker         | Linux system                      |
| Victim           | Linux web server                  |
| Environment      | Isolated virtual lab              |
| Network Scanning | Nmap                              |
| Web Scanning     | Nikto                             |
| Log Analysis     | grep and Linux command-line tools |

## Objectives

* Simulate network reconnaissance against a Linux web server
* Identify exposed services and web server information
* Generate security events through controlled scanning activity
* Analyze web server logs for evidence of the simulated attack
* Identify indicators associated with reconnaissance activity
* Demonstrate how offensive activity can be detected from the victim's perspective
* Recommend defensive measures to improve detection and security

## Methodology

### 1. Attacker Reconnaissance

The attacker Linux system was used to perform reconnaissance against the victim system.

Nmap was used to identify available hosts, open ports, and running services.

### 2. Web Server Scanning

Nikto was used to perform a security assessment of the victim's web server.

The scanning activity generated requests that could later be identified in the victim's web server logs.

### 3. Defensive Investigation

After completing the simulated attack, the investigation was conducted from the victim system.

Linux command-line tools, including `grep`, were used to search and analyze log files for evidence of the scanning activity.

The investigation focused on identifying:

* Source IP addresses
* HTTP requests
* Requested resources
* Suspicious scanning patterns
* Evidence of automated reconnaissance
* Timestamps associated with the activity

### 4. Evidence Analysis

The captured log data was analyzed to determine whether the activity observed on the victim system corresponded with the actions performed from the attacker system.

This demonstrated how a defender can use system and web server logs to reconstruct and identify suspicious network activity.

### 5. Remediation Recommendations

Based on the findings, defensive recommendations were developed to reduce the likelihood and impact of similar activity.

Recommendations include:

* Monitor web server access logs
* Centralize and retain security logs
* Alert on abnormal scanning patterns
* Restrict unnecessary network services
* Use network segmentation where appropriate
* Keep web server software and operating systems patched
* Implement intrusion detection and monitoring capabilities
* Establish procedures for investigating suspicious source addresses and requests

## Tools Used

* **Nmap** — Network discovery and service enumeration
* **Nikto** — Web server security scanning
* **grep** — Log searching and analysis
* **Linux command-line tools** — Investigation and evidence analysis

## Skills Demonstrated

* Network reconnaissance
* Web server security assessment
* Linux
* Nmap
* Nikto
* Log analysis
* Threat detection
* Security monitoring
* Incident investigation
* Defensive security
* Red team / blue team methodology
* Technical documentation

## Red Team / Blue Team Workflow

This project demonstrates both offensive and defensive perspectives:

**Red Team**

1. Perform network reconnaissance
2. Identify exposed services
3. Scan the web server
4. Generate observable security events

**Blue Team**

1. Examine the victim system
2. Review web server logs
3. Identify suspicious activity
4. Correlate activity with the simulated attack
5. Recommend remediation

## Evidence

The accompanying presentation contains screenshots documenting the lab environment, scanning activity, log analysis, findings, and remediation recommendations.

## Disclaimer

This project was conducted in an authorized, isolated virtual laboratory environment for educational and cybersecurity training purposes. No unauthorized systems were targeted.
