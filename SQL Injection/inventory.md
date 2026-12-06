## Title
Potential Time-Based Blind SQL Injection in Student Records Search

## Description
**Affected URL:** https://inventory.pwnedbox.site/

The student directory search appears susceptible to time-based blind SQL injection through the GET parameter `search`. The reported test produced an approximately ten-second response delay, suggesting that search input may be incorporated into an unsafe database query.

## Steps to Reproduce

1. Open https://inventory.pwnedbox.site/directory.php in the authorized lab environment.
2. Enter a normal search term in the student directory and submit the search form.
3. Capture the GET request using Burp Suite and identify the `search` parameter.
4. Record the response time of the normal request as a baseline.
5. Review the reported time-based injection test in Burp Intruder.
6. Compare the normal and delayed responses, including their response lengths and status codes.
7. Check whether the reported delay is reproducible and distinguish it from ordinary network latency.

## POC (Proof of Concept)

**Lab Address:** https://inventory.pwnedbox.site/

**HTTP Method:** GET

**Affected Parameter:** `search`

**Screenshot 1:** Student search page and captured GET request showing the search parameter.


**Screenshot 2:** Burp Intruder results showing the approximately ten-second response delay.


## Impact

- If confirmed, blind SQL injection could expose confidential student records and other database information.
- Unsafe query construction may compromise the confidentiality and integrity of stored application data.
- Additional database operations could become possible depending on the permissions assigned to the application database account.

## Remediation

- Use parameterized queries and prepared statements for student directory searches.
- Apply server-side input validation without relying on validation alone to prevent SQL injection.
- Restrict database account privileges to the minimum required and prevent detailed database errors from being exposed to users.
