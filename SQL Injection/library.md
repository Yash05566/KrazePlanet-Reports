## Title
Potential Time-Based SQL Injection in Book Search

## Description
**Affected URL:** https://library.pwnedbox.site/

The book search feature appears susceptible to SQL Injection through the GET parameter `q`. The reported testing produced an approximately ten-second response delay, suggesting that search input may be incorporated into a database query without proper parameterization.

## Steps to Reproduce

1. Open https://library.pwnedbox.site/ in the browser.
2. Locate the book search functionality and enter a normal search term.
3. Capture the GET request using Burp Suite and identify the `q` parameter.
4. Review the recorded Intruder results from the authorized lab assessment.
5. Compare the baseline response time with the response time recorded during SQL Injection testing.
6. Document the observed delay and verify its consistency before concluding that database execution is responsible.

## POC (Proof of Concept)

**Lab Address:** https://library.pwnedbox.site/

**HTTP Method:** GET

**Affected Parameter:** `q`

**Screenshot 1:** Book search page and captured GET request showing the `q` parameter.


**Screenshot 2:** Burp Intruder results showing the approximately ten-second response delay.


## Impact

- Improper handling of search input could expose confidential database information.
- If SQL Injection is confirmed, unauthorized database operations may be possible depending on the application's database permissions.
- Repeated database delays could negatively affect application responsiveness and availability.

## Remediation

- Use prepared statements with bound parameters for all book search queries.
- Validate search input on the server and enforce reasonable input length limits.
- Restrict database account privileges to the operations required by the application.
- Return generic error messages to users while recording database errors securely on the server.
