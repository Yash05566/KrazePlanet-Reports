## Title
Time-Based Blind SQL Injection in User-Agent Header

## Description
**Affected URL:** https://stats.pwnedbox.site/

**Affected Header:** `name`

The contact form appears vulnerable to Time-Based Blind SQL Injection through the `name` POST parameter. Testing produced a response delay of approximately 10 seconds, indicating that user-supplied input may be processed within SQL queries without proper parameterization.

## Steps to Reproduce

1. Open https://stats.pwnedbox.site/ and navigate to the Contact Us form.
2. Fill in all the required fields and enter a test value in the Name field.
3. Submit the form and intercept the POST request to `/index.php` using Burp Suite.
4. Send the captured request to Burp Suite Intruder and identify the `name` parameter.
5. Review the time-based SQL Injection test performed on the `name` parameter.
6. Compare the response times of normal and modified requests.
7. Observe the significant response delay in the modified request, indicating potential Time-Based Blind SQL Injection.

## POC (Proof of Concept)

**Screenshot 1:** Contact form submission and captured POST request showing the User-Agent header.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/814a5a2d-0df9-4cba-8f8d-aefc96be1344" />

**Screenshot 2:** Burp Suite Intruder results displaying the significant response time difference.

<img width="956" height="500" alt="image" src="https://github.com/user-attachments/assets/ed717cb4-a70b-4640-b826-634453d28d01" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could affect the confidentiality and integrity of application records.
- Insufficient database access restrictions may allow unauthorized database operations and increase the overall security impact.

## Remediation

- Implement prepared statements with bound parameters for queries involving HTTP header values.
- Treat all incoming HTTP headers as untrusted input and apply appropriate server-side validation.
- Restrict database account permissions and prevent internal database errors from being disclosed to users.
