## Title
Time-Based Blind SQL Injection in Menu Item Tagging

## Description
**Affected URL:** https://menu.pwnedbox.site/

**Affected Parameter:** `item_id`

The menu item tagging functionality appears vulnerable to Time-Based Blind SQL Injection through the `item_id` POST parameter. Testing produced a reported response delay of approximately 15 seconds, indicating potentially unsafe handling of user input within database queries.

## Steps to Reproduce

1. Open https://menu.pwnedbox.site/index.php in the browser.
2. Navigate to the **Add Tags to Menu Item** section.
3. Enter the required restaurant ID, menu ID, and menu item ID.
4. Select an available tag and submit the form.
5. Capture the POST request using Burp Suite and send it to Repeater.
6. Identify the `item_id` parameter in the request body.
7. Compare the response times of the normal and modified requests.
8. Document the reported delay and check whether the timing difference is consistent across the recorded results.

## POC (Proof of Concept)

**Screenshot 1:** Menu item tagging form and captured POST request showing the affected parameter.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/a1c03a4a-5788-4363-88f6-234c6e4221e9" />

**Screenshot 2:** Burp Suite Intruder results showing the delayed server response.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/967b503d-42f2-49e0-9f0b-1602f2cf0553" />

## Impact

- Unauthorized users may gain access to sensitive information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of restaurant and menu records.
- Depending on database permissions, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries.
- Enforce strict integer validation for the `item_id` parameter on the server side.
- Restrict database account privileges and prevent internal database errors from being disclosed to users.
