## Title
Potential Time-Based SQL Injection in Review Comments

## Description
**Affected URL:** https://reviews.pwnedbox.site/

**Affected Parameter:** `comment`

The review comment functionality appears susceptible to time-based SQL Injection through the POST parameter `comment`. The reported assessment identified a significant response delay when testing SQL expressions, suggesting that comment input may be incorporated into an unsafe database query.

## Steps to Reproduce

1. Open https://reviews.pwnedbox.site/ in the browser.
2. Navigate to a review and submit a test comment within the authorized lab.
3. Capture the comment submission POST request using Burp Suite.
4. Identify the `comment` parameter and review the recorded Intruder test results.
5. Compare the normal response time with the response time recorded during the SQL Injection assessment.
6. Document the observed delay and repeat the timing comparison to rule out ordinary network latency.

## POC (Proof of Concept)

**Screenshot 1:** Review comment form and captured POST request in Burp Suite.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/c8f6ac69-52e0-421d-a9e3-287e7fdd193d" />

**Screenshot 2:** Intruder results showing the SQL Injection test and delayed response.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/10abf6a1-6f7f-4023-80a7-851cdd37f1b8" />

## Impact

- Unsafe database query construction may expose confidential application information.
- Depending on database permissions, successful exploitation could affect the integrity of stored reviews and other records.
- Database processing delays may affect application responsiveness and availability.

## Remediation

- Use prepared statements with bound parameters for all comment insertion queries.
- Apply server-side input validation and handle database errors without exposing internal query details.
- Restrict database account permissions to the operations required by the comment functionality.
