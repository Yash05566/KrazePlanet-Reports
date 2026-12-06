## Title
Time-Based Blind SQL Injection in WooCommerce Coupon Reports

## Description
**Affected URL:** https://coupons.pwnedbox.site/

**Affected Parameter:** `coupon_codes`

The coupon usage reporting functionality appears vulnerable to Time-Based Blind SQL Injection through the `coupon_codes` GET parameter. Testing produced a reported response delay of approximately 10 seconds, indicating potentially unsafe processing of coupon input within database queries.

## Steps to Reproduce

1. Open https://coupons.pwnedbox.site/ in the browser.
2. Log in using an authorized administrator account.
3. Navigate to WooCommerce → Reports.
4. Select the **Coupons by Date** report.
5. Enter a test coupon value and click Update.
6. Capture the GET request using Burp Suite Proxy.
7. Send the captured request to Burp Suite Intruder.
8. Identify the `coupon_codes` parameter in the request.
9. Review the time-based SQL Injection test performed on the affected parameter.
10. Compare the response times of normal and modified requests.
11. Observe the reported response delay of approximately 10 seconds.

## POC (Proof of Concept)

**Screenshot 1:** WooCommerce coupon report page and captured GET request showing the affected parameter.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/835aef0a-2df2-4916-8d2c-84b0bd3d6dd6" />

**Screenshot 2:** Burp Suite Intruder results displaying the delayed server response.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/b87cc56b-eaad-4190-90a2-8c6f7f09babd" />

## Impact

- Unauthorized users may gain access to confidential information stored within the database.
- The vulnerability could compromise the confidentiality and integrity of coupon records and store-related information.
- Depending on database account privileges, unauthorized database operations may become possible.

## Remediation

- Implement prepared statements with bound parameters for all database queries involving coupon values.
- Enforce strict server-side validation of coupon input according to its expected format.
- Restrict database account permissions and prevent internal database errors from being disclosed to users.
