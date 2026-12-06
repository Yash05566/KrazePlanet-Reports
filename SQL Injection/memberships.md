## Title
Time-Based Blind SQL Injection in Acronis Login Portal

## Description
**Affected URL:** https://memberships.pwnedbox.site/

**Affected Parameter:** `log`

The membership login functionality appears vulnerable to Time-Based Blind SQL Injection through the `log` POST parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe processing of login input within database queries.

## Steps to Reproduce

1. Open https://memberships.pwnedbox.site/ in the browser.
2. Navigate to the Acronis Membership login page.
3. Enter a test username and password in the login form.
4. Submit the form and capture the POST request using Burp Suite Proxy.
5. Send the captured request to Burp Suite Intruder.
6. Identify the `log` parameter in the request body.
7. Compare the normal response time with the response time recorded during the SQL Injection assessment.
8. Document the observed delay and repeat the timing comparison to rule out ordinary network latency.

## POC (Proof of Concept)

**Screenshot 1:** Acronis login page and captured POST request showing the affected login parameter.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/7538fbcf-cbd5-4e76-a9cf-03d10498ab27" />

**Screenshot 2:** Burp Suite Intruder results displaying the significant response time difference.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/43587ace-7d0c-4d33-b0e7-5174b015dd65" />

## Impact

- Unauthorized users may gain access to sensitive information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of membership records and account information.
- Depending on database account privileges, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all authentication-related database queries.
- Enforce server-side validation of usernames and email addresses according to their expected formats.
- Restrict database account privileges and prevent internal database errors from being disclosed to users.
