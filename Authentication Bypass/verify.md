## Title
Email Verification Status Manipulation Through OTP Response Tampering

## Description
**Affected URL:** https://verify.pwnedbox.site/

The application appears to rely on the verification response when displaying the email verification status. According to the supplied test results, modifying an unsuccessful OTP response causes the dashboard to present the account as verified even though an incorrect code was submitted.

This behavior indicates insufficient separation between the client-side verification display and the authoritative server-side account state. Whether the modification also changes persistent verification status or grants access to restricted functionality requires further validation.

## Steps to Reproduce

1. Access https://verify.pwnedbox.site/ and register an authorized test account.
2. Review the reported test involving an incorrect OTP (`112233`).
3. Examine the verification response associated with `https://verify.pwnedbox.site/?action=verify` in Burp Suite.
4. Compare the original and modified responses documented in the test evidence.
5. Verify whether the dashboard status persists after refreshing or signing in again.

**Verification Endpoint:** https://verify.pwnedbox.site/?action=verify

## POC

**Screenshot 1:** Verification interface displaying the incorrect OTP during the authorized assessment.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/9938408e-57a2-49db-b937-5028df3b3ece" />

**Screenshot 2:** Original response containing `verify: false` and `Invalid OTP`.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/b6c64d52-b85e-441e-8026-811951197396" />

**Screenshot 3:** Altered response containing `verify: true` and `Valid OTP`.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/75c82e5b-0133-49fc-b1b8-46bca8747f29" />

**Screenshot 4:** Dashboard presenting the Email Verified indicator following the response modification.

<img width="959" height="379" alt="image" src="https://github.com/user-attachments/assets/8b923e0e-05b1-4b29-a871-49db5f755b21" />

## Impact

- An inaccurate verification indicator may misrepresent the actual account status.
- Email ownership checks could be undermined if protected backend operations trust client-controlled verification data.
- A persistent server-side bypass could permit unverified accounts to access functionality intended exclusively for verified users.

## Remediation

- Maintain authoritative email verification status exclusively on the server and enforce it for protected operations.
- Validate OTP correctness, expiration, single-use restrictions, and attempt limits on the backend.
- Derive dashboard verification indicators from trusted server-side account records rather than locally modified responses.
