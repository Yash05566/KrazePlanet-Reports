## Title
Time-Based Blind SQL Injection in Rocket.Chat Event Statistics

## Description
**Affected URL:** https://events.pwnedbox.site/

**Affected Parameter:** `new`

The event statistics functionality appears vulnerable to Time-Based Blind SQL Injection through the `new` GET parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe processing of user input within database queries.

## Steps to Reproduce

1. Open https://events.pwnedbox.site/index.php in the browser.
2. Navigate to the Rocket.Chat event statistics functionality.
3. Capture the GET request using Burp Suite Proxy.
4. Send the captured request to Burp Suite Intruder.
5. Identify the `new` parameter in the request.
6. Review the time-based SQL Injection test performed on the affected parameter.
7. Compare the response times of normal and modified requests.
8. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** Rocket.Chat website and captured event statistics request showing the affected parameter.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/340f22ad-0e0e-4b99-b2b7-c82e92ece5cb" />

**Screenshot 2:** Burp Suite Intruder results displaying the significant response time difference.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/b1fa6aeb-5fbd-4089-ae4b-a4852f7ccc82" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of event statistics and other application records.
- Depending on database account permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce strict server-side validation of the `new` parameter according to its expected data type.
- Restrict database account privileges and prevent internal database errors from being disclosed to users.
