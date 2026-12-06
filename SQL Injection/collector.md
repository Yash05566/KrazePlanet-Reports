## Title
Time-Based Blind SQL Injection in User-Agent Header

## Description
**Affected URL:** https://collector.pwnedbox.site/

**Affected Header:** `User-Agent`

The CSV to JSON Converter appears vulnerable to Time-Based Blind SQL Injection through the HTTP `User-Agent` header. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe processing of header values within database queries.

## Steps to Reproduce

1. Open https://collector.pwnedbox.site/index.php?url=aa in the browser.
2. Locate the CSV Dataset URL input field.
3. Enter a test value and click the **Convert** button.
4. Capture the GET request using Burp Suite Proxy.
5. Identify the `User-Agent` header in the captured request.
6. Review the time-based SQL Injection test performed on the affected header.
7. Compare the response times of normal and modified requests.
8. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** CSV to JSON Converter page and captured GET request in Burp Suite.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/a1ccc489-a358-4acf-8d89-33877b48d101" />

**Screenshot 2:** Burp Suite results showing the modified User-Agent header and delayed server response.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/622fb8b8-63a1-47a9-8544-f0b27dab2189" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could affect the confidentiality and integrity of application records.
- Insufficient database access restrictions may allow unauthorized database operations and increase the overall security impact.

## Remediation

- Implement prepared statements with bound parameters for database queries involving HTTP headers.
- Treat all HTTP header values as untrusted input and apply appropriate server-side validation.
- Restrict database account permissions and prevent internal database errors from being disclosed to users.
