## Title
Time-Based Blind SQL Injection in IntenseDebate Comment History

## Description
**Affected URL:** https://directoryapi.pwnedbox.site/

**Affected Parameter:** `siteId`

The Comment History functionality appears vulnerable to Time-Based Blind SQL Injection through the `siteId` GET parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe handling of user input within database queries.

## Steps to Reproduce

1. Open https://directoryapi.pwnedbox.site/index.php?siteId=1001 in the browser.
2. Navigate to the Comment History section.
3. Capture the GET request using Burp Suite Proxy.
4. Send the captured request to Burp Suite Intruder.
5. Identify the `siteId` parameter in the request.
6. Review the time-based SQL Injection test performed on the affected parameter.
7. Compare the response times of normal and modified requests.
8. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** Comment History page and captured GET request showing the siteId parameter.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/0359c75d-63ce-4bf7-8ca2-6b7ba7e536b2" />

**Screenshot 2:** Burp Suite Intruder results displaying the significant response time difference.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/530f4965-f069-47ef-a7dd-0c73d7932e56" />

## Impact

- Unauthorized users may gain access to sensitive information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of comment records and other application data.
- Depending on database account permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce strict server-side integer validation for the `siteId` parameter.
- Restrict database account privileges and prevent internal database errors from being disclosed to users.
