## Title
Potential Integer-Based SQL Injection in Place Search

## Description
**Affected URL:** https://orders.pwnedbox.site/

**Affected Parameter:** `name_to_find`

The place search functionality appears vulnerable to Time-Based Blind SQL Injection through the GET parameter `name_to_find`. The reported testing produced a response delay of approximately 10 seconds, indicating potentially unsafe SQL query handling.

## Steps to Reproduce

1. Open https://orders.pwnedbox.site/ in the browser.
2. Locate the **Find Place With Your Name** feature.
3. Enter `new york` in the search field and submit it.
4. Capture the GET request using Burp Suite.
5. Identify the `name_to_find` parameter in the captured request.
6. Review the time-based SQL Injection testing results in Burp Suite Intruder.
7. Compare the normal and modified request response times.
8. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** Place search page and captured GET request showing the affected parameter.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/9128bcba-01f1-4119-b67b-0291e8819c95" />

**Screenshot 2:** Burp Suite Intruder results displaying the significant response time difference.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/700cf1a1-e528-496e-891b-06485bbd7aaa" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could affect the confidentiality and integrity of application records.
- Depending on database permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters to prevent SQL Injection.
- Perform server-side validation of all search values before processing database requests.
- Enforce minimum database privileges and prevent internal database errors from being disclosed to users.
