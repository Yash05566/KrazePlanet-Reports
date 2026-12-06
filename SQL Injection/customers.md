## Title
Time-Based Blind SQL Injection in MTN Customer Login

## Description
**Affected URL:** https://customers.pwnedbox.site/

**Affected Parameter:** `pin`

The customer login functionality appears vulnerable to Time-Based Blind SQL Injection through the `pin` POST parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe handling of user input within database queries.

## Steps to Reproduce

1. Open https://customers.pwnedbox.site/index.php in the browser.
2. Navigate to the MTN customer login page.
3. Enter a test phone number and PIN.
4. Click Continue and capture the POST request using Burp Suite.
5. Send the captured request to Burp Suite Intruder.
6. Identify the `pin` parameter in the request body.
7. Review the time-based SQL Injection test performed on the affected parameter.
8. Compare the response times of normal and modified requests.
9. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** MTN customer login page and captured POST request showing the PIN parameter.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/d4fe26a2-e50b-4f88-8cd3-d6d5270845ca" />

**Screenshot 2:** Burp Suite Intruder results displaying the delayed server response.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/0403d13c-d345-4c56-974b-153a31bd609a" />

## Impact

- Unauthorized users may gain access to sensitive customer information stored in the database.
- The vulnerability could compromise the confidentiality and integrity of customer records.
- Depending on database account privileges, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all authentication-related database queries.
- Enforce server-side PIN format validation and reject unexpected input.
- Restrict database account permissions and prevent internal database errors from being disclosed to users.
