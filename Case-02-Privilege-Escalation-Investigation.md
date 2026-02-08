# Case 02 – Privilege Escalation Investigation

## Scenario

A standard user account was unexpectedly added to the local Administrators group.
This indicates a possible privilege escalation attempt.

Privilege escalation is a critical security threat where a normal user gains administrative access.

---

## Investigation Objective

- Detect unauthorized privilege changes
- Identify suspicious account elevation
- Analyze security event logs
- Understand potential insider or attacker behavior

---

## Key Security Events Monitored

### Event ID 4728
A member was added to a privileged group

### Event ID 4732
User added to local Administrators group

### Event ID 4672
Special privileges assigned during login

### Event ID 4624
Successful login

---

## Event Log Evidence

### Event ID 4732 – User Added to Administrators Group

Time: 14:22:10  
Event ID: 4732  
Group Name: Administrators  
Member Added: User_James  
Performed By: Administrator  

This indicates a privilege change action.

---

### Event ID 4624 – Successful Login

Time: 14:21:55  
Account Name: Administrator  
Logon Type: 2 (Interactive login)

This shows admin login just before the privilege change.

---

### Event ID 4672 – Admin Privileges Assigned

Time: 14:22:12  
Account Name: User_James  
Privileges: SeDebugPrivilege, SeBackupPrivilege  

This confirms elevated access granted.

---

## Exception / Anomaly Detection

### Normal Behavior

- Admin group changes are rare
- Usually done during planned maintenance
- Documented and approved

Example:
- IT team adds a user temporarily
- Action recorded and monitored

---

### Suspicious Behavior (Anomaly)

Detected pattern:

- Standard user added to admin group
- No change request
- Action performed immediately after admin login
- No documentation

This indicates possible privilege misuse.

---

## Suspicious Strings Observed in Logs

Security teams look for:

- "Member Added: User_James"
- "Group Name: Administrators"
- "Privileges: SeDebugPrivilege"
- "Account Name: Administrator"

Repeated patterns like this suggest privilege escalation.

---

## Investigation Analysis

Key findings:

1. Admin login occurred
2. Immediately after, a normal user was added to Administrators group
3. New elevated privileges assigned
4. No official approval recorded

Conclusion:

This activity strongly indicates a privilege escalation event.

Possible reasons:
- Insider misuse
- Compromised admin credentials
- Unauthorized system access

---

## Security Risk

If not detected:

- User gains full system control
- Can install malware
- Can create hidden admin accounts
- Can disable security tools

This is a high-risk incident.

---

## SIEM Detection Logic

SOC teams create alerts when:

IF:
- Event ID 4732 occurs
- New user added to Administrators group
- Outside change window

THEN:
Trigger privilege escalation alert

---

## CyberArk Relevance

CyberArk helps prevent such risks by:

- Controlling admin access
- Monitoring privileged sessions
- Recording admin activities
- Enforcing least privilege

This reduces unauthorized privilege elevation.

---

## Recommended Mitigation

- Remove unauthorized user from admin group
- Reset admin credentials
- Investigate admin login source
- Enable privileged access monitoring
