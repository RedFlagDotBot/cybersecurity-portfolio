# 03 — Active Directory Security Lab

## Objective

Build a small Active Directory lab to understand common misconfigurations, identity exposure, privilege paths and hardening recommendations.

## Lab Scope

- Windows Server Domain Controller
- Windows client workstation
- Optional Linux/Kali analysis VM
- Private virtualization network only

[DIAGRAM_REQUIRED: Lab diagram showing domain controller, workstation, attacker/analysis VM and network segment.]

## Skills Demonstrated

- Active Directory basics
- Users, groups and privileges
- GPO review
- Kerberos/LDAP concepts
- Windows event logs
- Hardening recommendations

## Step 1 — Domain Setup

[SCREENSHOT_REQUIRED: Server Manager or AD Users and Computers showing the lab domain. Blur machine names if needed.]

[TEXT_REQUIRED: Describe the domain, users and groups created for the lab.]

## Step 2 — Baseline Enumeration

[SCREENSHOT_REQUIRED: Safe enumeration output. Example: `net user /domain`, `net group /domain`, or PowerShell AD cmdlets.]

[TEXT_REQUIRED: Explain what was enumerated and why this matters defensively.]

## Step 3 — Misconfiguration Review

[SCREENSHOT_REQUIRED: Example of a lab-only misconfiguration, such as weak group membership, exposed share permissions, or insecure GPO.]

## Findings

| ID | Severity | Finding | Evidence | Recommendation |
|---|---|---|---|---|
| AD-001 | [TBD] | [TBD] | [TBD] | [TBD] |

## Hardening Recommendations

[TEXT_REQUIRED: Include realistic actions: least privilege, group review, password policy, SMB restrictions, local admin control, logging, backup of AD, tiering concepts.]

## Interview Talking Point

I built an AD lab to connect my infrastructure background with security analysis. The goal was not only to enumerate objects, but to understand how identity misconfigurations become risk and how to document practical remediation.
