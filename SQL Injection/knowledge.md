## Title
Time-Based Blind SQL Injection in Publication Search

## Description
**Affected URL:** https://knowledge.pwnedbox.site/

**Affected Parameter:** `authors`

The publication search functionality appears vulnerable to Time-Based Blind SQL Injection through the `authors` POST parameter. The reported testing produced a response delay of approximately 10 seconds, indicating improper handling of user input within database queries.

## Steps to Reproduce

1. Open https://knowledge.pwnedbox.site/index.php in the browser.
2. Navigate to the Publications section.
3. Enter a sample value in the Author(s) search field.
4. Submit the search form and capture the POST request using Burp Suite.
5. Identify the `authors` parameter in the captured request.
6. Review the time-based SQL Injection testing results in Burp Suite Intruder.
7. Compare the response times of normal and modified requests.
8. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** Publications search page and captured POST request showing the authors parameter.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/f588d46f-0ddc-4164-8175-f9b9f3475f2e" />

**Screenshot 2:** Burp Suite Intruder results displaying the delayed server response and publication data.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/349db973-7b83-46d4-85fe-7edef93772fb" />

## Impact

- Unauthorized users may gain access to confidential information stored in the database.
- The vulnerability could compromise the confidentiality and integrity of publication records.
- Depending on database permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for database queries.
- Perform server-side validation of all publication search inputs.
- Restrict database account privileges and prevent internal database errors from being exposed to users.
