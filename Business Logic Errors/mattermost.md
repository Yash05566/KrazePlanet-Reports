## Title
Potential Email Verification Bypass in Customer Portal

## Description
**Affected URL:** https://mattermost.pwnedbox.site/

The customer portal appears to handle email verification inconsistently. The supplied assessment describes an unsuccessful verification response followed by a successful response. Further testing is required to establish whether an incorrect code can actually activate an account without proving email ownership.

## Steps to Reproduce

1. Open https://mattermost.pwnedbox.site/ and register an authorized test account using an email address you control.
2. Review the verification email and identify the active six-digit verification challenge.
3. Use `112233` as an incorrect test code, provided it differs from the actual code.
4. Inspect the `POST /api/v1/users/verify-email-complete` request and its response in Burp Suite.
5. Compare the reported `"ok": false` and `"ok": true` responses and document whether the account verification state actually changes.
6. Check whether the profile becomes accessible and whether the server records the email as verified.

## POC (Proof of Concept)

**Lab Address:** https://mattermost.pwnedbox.site/

**Screenshot 1:** Verification email showing the received code.


**Screenshot 2:** Incorrect code submitted with a failed verification response.


**Screenshot 3:** Response from the subsequent verification attempt.


**Screenshot 4:** Account profile showing the resulting verification status.


## Impact

- If confirmed, the weakness could allow account activation without demonstrating ownership of the registered email address.
- Inconsistent verification controls could undermine the reliability of registered account information.
- Accounts with unverified email addresses could potentially abuse features intended for verified users.

## Remediation

- Bind verification codes to the corresponding account and active challenge, and validate them on the server.
- Enforce expiration, attempt limits, and atomic single-use verification.
- Grant verified-account privileges only after successful server-side validation of the verification challenge.
