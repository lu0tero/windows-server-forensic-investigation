# Windows Server Incident – Digital Forensics Investigation

## Overview

Practical digital forensics investigation completed as part of the Cybersecurity Master's Degree at IMF Smart Education.

The exercise involved investigating a suspected compromise of a Windows Server 2016 environment following suspicious activities, including unauthorized file modifications and the execution of network scanning software.

The objective was to reconstruct the attack timeline, identify suspicious activity, analyze forensic artifacts, and document the findings in a structured forensic report.

## Investigation Scope

- **Target System:** Windows Server 2016
- **Hostname:** WIN-SF01JTM2DHI
- **Forensic Tool:** Windows Live Response (WLR)
- **Analysis Type:** Host-based Digital Forensics
- **Scope:** Analysis of collected forensic artifacts. Full disk forensic analysis was outside the scope.

## Methodology

The investigation followed a non-destructive approach, working exclusively with copies of the collected forensic artifacts.

The analysis included:

- Windows Event Log examination.
- Network connection analysis.
- Process and service investigation.
- Remote Desktop Protocol (RDP) activity analysis.
- Account modification and authentication event investigation.
- Attack timeline reconstruction.

## Evidence Analyzed

The investigation included the following artifacts:

- `Security.evtx`
- `System.evtx`
- `Microsoft-Windows-RemoteDesktopServices-RdpCoreTS%4Operational.evtx`
- `netstat_anb_results.txt`
- `TCPView.txt`
- `nbtstat.txt`

## Key Findings

The investigation identified evidence consistent with a multi-stage system compromise:

- Suspicious account modifications associated with Event ID 4738.
- Repeated NTLM authentication activity (Event ID 4776).
- Evidence consistent with credential dumping activity involving Mimikatz.
- Installation of the Npcap driver (Event ID 7045).
- Suspicious external network communications.
- Multiple unauthorized RDP connections.
- Indicators associated with privilege escalation and possible process injection.

The analysis also identified a potential connection between the attack activity and the Zerologon vulnerability (CVE-2020-1472).

## Incident Timeline

The investigation reconstructed suspicious activity across two dates:

- **May 6, 2021:** Initial compromise, privilege escalation, credential-related activity, and network reconnaissance.
- **May 7, 2021:** Multiple remote access sessions through RDP, with the last recorded connection at 11:42:25 UTC.

## Skills Demonstrated

- Digital Forensics
- Windows Event Log Analysis
- Incident Investigation
- Network Artifact Analysis
- Authentication Log Analysis
- RDP Investigation
- Attack Timeline Reconstruction
- Incident Reporting

## Report

The complete forensic report, including the investigation methodology, evidence, technical analysis, conclusions, and recommendations, is available below.

📄 **[View Digital Forensics Investigation Report (PDF)](Forensic%20Analysis%20-%20%20Lucas%20Otero%20Spina.pdf)**

## Project Information

- **Field:** Digital Forensics & Incident Response (DFIR)
- **Type:** Academic Practical Project
- **Institution:** IMF Smart Education
- **Degree:** Master's Degree in Cybersecurity
- **Environment:** Windows Server 2016

## Disclaimer

This investigation was conducted for educational purposes using the forensic artifacts provided as part of the academic exercise. The findings and conclusions are limited to the available evidence and the defined investigation scope.
