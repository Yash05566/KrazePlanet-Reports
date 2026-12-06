## Title
Potential Time-Based Blind SQL Injection in Automattic Comment Settings

## Description
**Affected URL:** https://moderation.pwnedbox.site/

**Affected Parameter:** `acctid`

The comment settings feature appears vulnerable to Time-Based Blind SQL Injection through the GET parameter `acctid`. Reported testing produced a response delay of approximately 10–15 seconds, suggesting that account identifiers may be handled through unsafe database queries.

## Steps to Reproduce

1. Open https://moderation.pwnedbox.site/ in the authorized lab environment.
2. Navigate to **Settings → Comment Options** and access the comment replacement settings.
3. Capture the GET request using Burp Suite and identify the `opt` and `acctid` parameters.
4. Record the response time of a normal request as a baseline.
5. Review the reported time-based testing results for the `acctid` parameter in Burp Suite Intruder.
6. Compare the response times of the normal and modified requests.
7. Document the reported delay and check whether the timing difference is consistent across the recorded results.

## POC (Proof of Concept)

**Screenshot 1:** Comment settings page and captured GET request showing the account ID parameter.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/db20e32a-9121-4411-ae38-fe59e32d3602" />

**Screenshot 2:** Burp Suite Intruder results showing the delayed server response.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/84988bc8-d1da-4a53-a0e6-539d5be69695" />

## Impact

- Confidential account information could become accessible through unsafe database query handling.
- The weakness may compromise the confidentiality and integrity of stored application records.
- Additional unauthorized database operations could become possible depending on the permissions assigned to the application database account.

## Remediation

- Implement prepared statements with bound parameters for all account-related database queries.
- Validate account identifiers on the server and reject values that do not match the expected integer format.
- Restrict database privileges to essential operations and disable unnecessary database functionality.
