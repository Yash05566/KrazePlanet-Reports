## Title
Time-Based Blind SQL Injection in Online Application Submission

## Description
**Affected URL:** https://ajax.pwnedbox.site/

**Affected Parameter:** `entryid`

The online application submission functionality appears vulnerable to Time-Based Blind SQL Injection through the `entryid` POST parameter. Testing produced a delayed server response with an HTTP 504 status, indicating potentially unsafe processing of user input within database queries.

## Steps to Reproduce

1. Open https://ajax.pwnedbox.site/ in the browser.
2. Navigate to the Apply Online section of the DoD IT Personnel Portal.
3. Complete the required application fields using test data.
4. Submit the form and capture the POST request using Burp Suite Proxy.
5. Send the captured request to Burp Suite Intruder.
6. Identify the `entryid` parameter in the request body.
7. Compare the normal response time with the response time recorded during the SQL Injection assessment.
8. Document the observed delay and repeat the timing comparison to rule out ordinary network latency.

## POC (Proof of Concept)

**Screenshot 1:** Online application form and captured POST request showing the entryid parameter.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/1d734275-d336-4c5a-8821-dcfad06c4570" />

**Screenshot 2:** Burp Suite Intruder results displaying the delayed response and HTTP 504 status.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/768fd775-e49f-4cc2-928d-7695f5287521" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of application records.
- Repeated execution of time-consuming database queries may consume server resources and affect application availability.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce strict server-side validation of the `entryid` parameter according to its expected data type.
- Restrict database account privileges and configure appropriate query execution timeouts.
