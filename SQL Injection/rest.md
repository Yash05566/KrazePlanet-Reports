## Title
Time-Based Blind SQL Injection in Outlet Registration API

## Description
**Affected URL:** https://rest.pwnedbox.site/

**Affected Input:** Sales Lead Identifier

The consumer onboarding API appears vulnerable to Time-Based Blind SQL Injection through the sales lead identifier in the request URL. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe handling of user-controlled identifiers within database queries.

## Steps to Reproduce

1. Open https://rest.pwnedbox.site/ in the browser.
2. Navigate to the **Register Your Outlet** section.
3. Complete the required outlet registration details.
4. Submit the form and capture the PUT request using Burp Suite Proxy.
5. Send the captured request to Burp Suite Intruder.
6. Identify the sales lead identifier in the request URL.
7. Review the time-based SQL Injection test performed on the affected identifier.
8. Compare the response times of normal and modified requests.
9. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** Outlet registration page and captured PUT request showing the sales lead identifier.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/804c9832-dddf-467a-9adc-35138d7bb064" />

**Screenshot 2:** Burp Suite Intruder results displaying the delayed server response.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/dd79445f-cd89-4b9c-855c-505cf22a38d6" />

## Impact

- Unauthorized users may gain access to sensitive information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of outlet registration and sales lead records.
- Depending on database account permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce strict server-side validation of sales lead identifiers according to their expected format and data type.
- Restrict database account privileges and prevent internal database errors from being disclosed to users.
