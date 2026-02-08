# CyberArk Protection Mapping – Privileged Access Security

## Objective

This document explains how CyberArk protects against the privileged access risks
identified in the investigation cases within this repository.

Focus areas:
- Brute-force protection
- Privilege escalation control
- Admin session monitoring
- Credential security

---

## Case 01 Mapping – Admin Brute Force Attack

### Risk Observed
- Multiple failed login attempts
- Target: Administrator account
- Possible password guessing attack

### How CyberArk Protects

CPM (Central Policy Manager):
- Automatically rotates admin passwords
- Password becomes unknown to users
- Prevents repeated brute-force success

Vault:
- Stores admin credentials securely
- No direct password exposure

PTA (Privileged Threat Analytics):
- Detects abnormal login patterns
- Alerts on repeated failures

Security Benefit:
Even if attacker tries guessing, password changes automatically.

---

## Case 02 Mapping – Privilege Escalation

### Risk Observed
- Normal user added to Administrators group
- Unauthorized elevation of access

### How CyberArk Protects

PSM (Privileged Session Manager):
- Records admin sessions
- Tracks who added users to admin group

Vault:
- Admin accounts accessed through CyberArk only
- Full traceability

Audit Logs:
- Every privileged action is logged

Security Benefit:
All privilege changes become traceable and monitored.

---

## Protection Against Insider Threats

CyberArk controls:

- Who can access admin credentials
- When access is allowed
- What actions are performed

PSM session recording helps detect:

- Suspicious admin behavior
- Unauthorized changes
- Policy violations

---

## Key CyberArk Components

Vault:
- Secure storage of privileged credentials

CPM:
- Password rotation and policy enforcement

PSM:
- Session monitoring and recording

PSMP:
- Secure access for Linux/Unix systems

PTA:
- Behavior analytics for privileged activity

---

## Enterprise Security Value

CyberArk reduces risks like:

- Credential theft
- Admin misuse
- Privilege escalation
- Lateral movement

---

## Interview Relevance

This project demonstrates understanding of:

- Privileged account risks
- Real attack scenarios
- How CyberArk mitigates those risks
- PAM security concepts
