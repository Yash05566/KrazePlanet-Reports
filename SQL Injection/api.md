## Title
Time-Based Blind SQL Injection in inDrive Campaign API

## Description
**Affected URL:** https://api.pwnedbox.site/

**Affected Input:** URL Path Parameter

The Random Winner Generator functionality appears vulnerable to Time-Based Blind SQL Injection through a user-controlled URL path parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe processing of input within database queries.

## Steps to Reproduce

1. Open https://api.pwnedbox.site/ in the browser.
2. Navigate to the inDrive campaign page.
3. Locate the Random Winner Generator functionality.
4. Trigger the winner-generation feature and capture the GET request using Burp Suite.
5. Identify the path segment between `/number_trips/1/` and `/phone`.
6. Review the time-based SQL Injection testing results in Burp Suite Intruder.
7. Compare the response times of normal and modified requests.
8. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** inDrive campaign page and captured API request showing the affected path parameter.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/d798f8d6-0cc9-44f4-adac-0196e5e73204" />

**Screenshot 2:** Burp Suite Intruder results displaying the delayed server response.

<img width="958" height="503" alt="image" src="https://github.com/user-attachments/assets/8a2af9de-b179-4c00-9aed-3055d84f9dd4" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of campaign records and application data.
- Depending on database account permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce strict server-side validation of URL path parameters according to their expected data types.
- Restrict database account privileges and prevent internal database errors from being disclosed to users.
