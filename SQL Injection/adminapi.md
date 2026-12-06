## Title
Time-Based Blind SQL Injection in Acronis Pages API

## Description
**Affected URL:** https://adminapi.pwnedbox.site/

**Affected Parameter:** `search`

The Pages search functionality appears vulnerable to Time-Based Blind SQL Injection through the `search` GET parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe handling of search input within database queries.

## Steps to Reproduce

1. Open https://adminapi.pwnedbox.site/ in the browser.
2. Log in using an authorized administrator account.
3. Navigate to the Pages section.
4. Enter a test value in the search field and click Search.
5. Capture the GET request using Burp Suite Proxy.
6. Send the captured request to Burp Suite Intruder.
7. Identify the `search` parameter in the request.
8. Review the time-based SQL Injection test performed on the affected parameter.
9. Compare the response times of normal and modified requests.
10. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** Acronis Admin Panel Pages section and captured GET request showing the search parameter.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/361bc30e-0cb5-4cd6-9a75-3dbf338c3af4" />

**Screenshot 2:** Burp Suite Intruder results displaying the significant response time difference.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/dbb12550-12aa-4637-b33c-d60a02d4bf9e" />

## Impact

- Unauthorized access to confidential database information may become possible.
- The vulnerability could compromise the confidentiality and integrity of administrative records and application data.
- Depending on database account privileges, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce server-side validation of search input according to its expected format and data type.
- Restrict database account permissions and prevent internal database errors from being disclosed to users.
