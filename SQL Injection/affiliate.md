## Title
Potential Time-Based Blind SQL Injection in Referer Header

## Description
**Affected URL:** https://affiliate.pwnedbox.site/

**Affected Header:** `Referer`

The application appears vulnerable to Time-Based Blind SQL Injection through the HTTP `Referer` header. The reported testing produced a response delay of approximately 10 seconds, suggesting that header values may be handled insecurely within database queries.

## Steps to Reproduce

1. Open https://affiliate.pwnedbox.site/ in the browser.
2. Capture the GET request using Burp Suite Proxy.
3. Identify the `Referer` header in the captured request.
4. Review the authorized time-based SQL Injection assessment in Burp Suite Intruder.
5. Compare the response times of the original and modified requests.
6. Observe the reported delay of approximately 10 seconds.
7. Record the timing difference as evidence of potential SQL Injection. Repeated measurements are necessary to distinguish database delays from ordinary network latency.

## POC (Proof of Concept)

**Screenshot 1:** SQL Injection Lab 107 and captured GET request showing the Referer header.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/e4d3d574-8682-4269-9491-d8afd2503f0d" />

**Screenshot 2:** Burp Suite Intruder results showing the delayed server response.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/519f5ea8-d3cf-40f6-914c-197935278958" />

## Impact

- Confidential database information may become accessible to unauthorized users.
- The weakness could compromise the confidentiality and integrity of stored application records.
- Depending on database account permissions, unauthorized database operations could become possible.

## Remediation

- Implement prepared statements with bound parameters for database queries involving HTTP header values.
- Treat all HTTP headers as untrusted input and enforce appropriate server-side validation.
- Limit database account privileges to essential operations and prevent internal database errors from being disclosed to users.
