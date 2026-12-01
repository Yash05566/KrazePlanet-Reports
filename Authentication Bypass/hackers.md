## Title
Email Verification State Manipulation During Account Registration

## Description
**Affected URL:** https://hackers.pwnedbox.site/

The registration workflow appears to rely on the verification response when determining whether a newly registered account has completed email verification. According to the supplied assessment, an unsuccessful verification attempt was subsequently displayed as successful following modification of the response in the browser's testing environment.

This behavior suggests insufficient separation between the verification interface and the authoritative account verification state. The observed result does not independently establish that the backend permanently marked the email address as verified. Additional evidence is necessary to distinguish a presentation-layer issue from a server-side verification bypass.

## Steps to Reproduce

1. Open https://hackers.pwnedbox.site/ and register an authorized lab test account.
2. Record the unsuccessful verification attempt using the incorrect test OTP `112233`.
3. Review the captured verification response and the reported response manipulation in Burp Suite.
4. Document the resulting registration interface and determine whether the reported verification state persists independently of the modified response.

## POC (Proof of Concept)

**Lab Address:** https://hackers.pwnedbox.site/

**Screenshot 1:** Registration verification interface displaying an unsuccessful code validation attempt.


**Screenshot 2:** Captured verification response showing the reported change in the success indicator.


**Screenshot 3:** Registration completion interface displaying the reported verified email status.


## Impact

- Incorrect verification indicators may misrepresent the ownership status of registered email addresses.
- If backend verification controls are also affected, registration may proceed without establishing email ownership.
- Insufficient verification enforcement could facilitate fraudulent registrations and misuse of account features.

## Remediation

- Maintain authoritative email verification state on the server and enforce it before granting restricted account access.
- Treat browser-side verification indicators as presentation data rather than authorization decisions.
- Apply short OTP validity periods, attempt limits, and single-use verification codes bound to the intended account.
