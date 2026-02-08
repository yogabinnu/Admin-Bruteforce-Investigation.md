# Case 01 – Privileged Account Brute Force Investigation (Advanced)

## Scenario

A sudden spike in failed login attempts was detected targeting the privileged account "Administrator".

This pattern suggests a possible brute-force attack attempting to compromise admin credentials.

---

## Investigation Objective

- Identify abnormal login behavior
- Detect brute-force indicators
- Analyze log anomalies
- Understand security risk to privileged accounts

---

## Windows Event Log Evidence

### Event ID 4625 – Failed Login Attempts

Sample log entries observed:

Time: 10:01:12  
Event ID: 4625  
Account Name: Administrator  
Logon Type: 10 (Remote Interactive)  
Source IP: 192.168.1.45  
Failure Reason: Unknown user name or bad password  

---

Time: 10:01:18  
Event ID: 4625  
Account Name: Administrator  
Logon Type: 10  
Source IP: 192.168.1.45  
Failure Reason: Bad password  

---

Time: 10:01:24  
Event ID: 4625  
Account Name: Administrator  
Logon Type: 10  
Source IP: 192.168.1.45  

Pattern observed:
- 35 failed attempts
- Within 6 minutes
- Same account targeted
- Same source IP

---

## Exception / Anomaly Indicators

### Normal Behavior

Typical login failures in an environment:

- 1–3 failed attempts
- Spread across different users
- Random time gaps

Example:
User: John  
Attempts: 2  
Time gap: 3 minutes  

This is normal.

---

### Suspicious Behavior (Exception Found)

Abnormal pattern detected:

- 35 failures
- Targeting ONLY Administrator
- Continuous attempts
- Very short time gap (5–10 seconds)
- Same IP repeating

This is NOT normal behavior.

---

## Suspicious Strings Observed in Logs

Indicators security teams look for:

- "Account Name: Administrator"
- "Logon Type: 10"
- "Failure Reason: Bad password"
- "Caller Process Name: winlogon.exe"
- "Source Network Address: 192.168.1.45"

Repeated appearance of the same values = attack pattern.

---

## Additional Critical Events

### Event ID 4740 – Account Lockout

Time: 10:07:02  
Account Name: Administrator  
Status: Account locked out  

This confirms brute-force threshold reached.

---

### Event ID 4672 – Privileged Logon

Indicates admin privileges assigned after successful login.

If seen after multiple 4625 events:
→ Possible account compromise.

---

## Investigation Analysis

Key anomalies identified:

1. High volume of failed attempts
2. Repeated targeting of privileged account
3. Consistent source IP
4. Short time interval between attempts
5. Lockout triggered

Conclusion:

This pattern strongly indicates an automated brute-force attack.

---

## SIEM Detection Logic (Splunk Thinking)

SOC teams create alerts using patterns like:

IF:
- Event ID 4625 repeated > 15 times
- Same account name
- Same IP
- Within 5 minutes

THEN:
Trigger brute-force alert

---

## Security Risk

If attacker succeeds:

- Full administrative access
- Disable security tools
- Create hidden users
- Extract sensitive data

This is a critical incident scenario.

---

## CyberArk Relevance

CyberArk prevents such attacks by:

- Rotating administrator passwords
- Vaulting privileged credentials
- Monitoring admin sessions
- Alerting on suspicious access

This reduces the risk of credential compromise.
