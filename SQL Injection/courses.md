## Title
SQL Injection in the Course ID GET Parameter

## Description
**Affected URL:** https://courses.pwnedbox.site/

The course retrieval functionality appears vulnerable to SQL Injection through the `id` GET parameter. The reported assessment identified database errors, multiple injection techniques, and enumeration of 31 MySQL tables, suggesting that user input is not safely separated from SQL queries.

## Steps to Reproduce

1. Open https://courses.pwnedbox.site/?id=1 in the authorized lab environment.
2. Record the database syntax error reported by the application.
3. Review the captured request and the results of the authorized Burp Suite and SQLmap assessment.
4. Verify that the reported injection findings relate to the `id` parameter.
5. Document the database metadata returned during testing without collecting sensitive user records.

## POC (Proof of Concept)

**Lab Address:** https://courses.pwnedbox.site/

**HTTP Method:** GET

**Affected Parameter:** `id`

**Screenshot 1:** Course page displaying a SQL syntax error.


**Screenshot 2:** Burp Suite Intruder results showing response time differences.


**Screenshot 3:** SQLmap output identifying the vulnerable GET parameter.


**Screenshot 4:** SQLmap results displaying the identified injection techniques.


**Screenshot 5:** Database enumeration output showing 31 MySQL tables.


## Impact

- Database structure and internal application information may be disclosed to unauthorized users.
- Confidential records could become accessible if the vulnerable query permits access to sensitive tables.
- Depending on database permissions, the weakness could affect the integrity and availability of stored information.

## Remediation

- Use prepared statements with bound parameters for all database queries involving user input.
- Validate course identifiers on the server and reject values that do not match the expected integer format.
- Return generic application errors and restrict database account permissions to the minimum required for normal functionality.
