## Title
Email Verification State Manipulation During Account Registration

## Description
**Affected URL:** https://hackers.pwnedbox.site/

The application improperly handles email verification responses during account registration. Modifying an unsuccessful verification response using Burp Suite allows the interface to display the email as verified without a valid OTP.

This indicates weak verification-state handling, although server-side verification bypass requires further confirmation.

## Steps to Reproduce

1. Open https://hackers.pwnedbox.site/ and register an authorized lab test account.
2. Record the unsuccessful verification attempt using the incorrect test OTP `112233`.
3. Review the captured verification response and the reported response manipulation in Burp Suite.
4. Document the resulting registration interface and determine whether the reported verification state persists independently of the modified response.

**Lab Address:** https://hackers.pwnedbox.site/

## POC

**Screenshot 1:** Registration verification interface displaying an unsuccessful code validation attempt.

<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/3f97cbe1-cfaf-46d4-9d32-441b6d51b0a9" />

**Screenshot 2:** Captured verification response showing the reported change in the success indicator.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/fc69d559-5cac-4dce-bc64-e8ee4e725043" />

**Screenshot 3:** Registration completion interface displaying the reported verified email status.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/01ee6643-e196-4f45-882c-f310e2e67390" />


## Impact

- Incorrect verification indicators may misrepresent the ownership status of registered email addresses.
- If backend verification controls are also affected, registration may proceed without establishing email ownership.
- Insufficient verification enforcement could facilitate fraudulent registrations and misuse of account features.

## Remediation

- Maintain authoritative email verification state on the server and enforce it before granting restricted account access.
- Treat browser-side verification indicators as presentation data rather than authorization decisions.
- Apply short OTP validity periods, attempt limits, and single-use verification codes bound to the intended account.
