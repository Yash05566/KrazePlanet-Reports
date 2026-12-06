## Title
SQL Injection in the Course ID GET Parameter

## Description
**Affected URL:** https://courses.pwnedbox.site/

The course retrieval functionality appears vulnerable to SQL Injection through the `id` GET parameter. The reported assessment identified database errors, multiple injection techniques, and enumeration of 31 MySQL tables, suggesting that user input is not safely separated from SQL queries.

## Steps to Reproduce

1. Navigate to https://courses.pwnedbox.site/?id=1 in the browser.
2. Capture the GET request using Burp Suite.
3. Identify the `id` parameter and test it for SQL Injection.
4. Observe the response delay during time-based SQL Injection testing.
5. Run SQLmap against the affected `id` parameter to validate the vulnerability.
6. Review the detected SQL Injection techniques and available database information.

**Lab Address:** https://courses.pwnedbox.site/

**HTTP Method:** GET

**Affected Parameter:** `id`

## POC (Proof of Concept)

**Screenshot 1:** Course page displaying a SQL syntax error.

<img width="959" height="411" alt="image" src="https://github.com/user-attachments/assets/c778cc5b-0c11-4fdd-be74-a9e84a2ea7a2" />

**Screenshot 2:** Burp Suite Intruder results showing response time differences.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/a2bdf5d1-b988-45bc-aec5-9bcdebf8551a" />

**Screenshot 3:** SQLmap output identifying the vulnerable GET parameter.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/b4dd8212-726a-4393-8c96-57a196dabe63" />

**Screenshot 4:** SQLmap results displaying the identified injection techniques.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/2e543e94-6565-48bd-a07a-7b6eff17636e" />


## Impact

- Database structure and internal application information may be disclosed to unauthorized users.
- Confidential records could become accessible if the vulnerable query permits access to sensitive tables.
- Depending on database permissions, the weakness could affect the integrity and availability of stored information.

## Remediation

- Use prepared statements with bound parameters for all database queries involving user input.
- Validate course identifiers on the server and reject values that do not match the expected integer format.
- Return generic application errors and restrict database account permissions to the minimum required for normal functionality.
