## Title
CSRF in Two-Factor Authentication Settings Leading to Security Downgrade

## Description
**Affected URL:** https://mfa.pwnedbox.site/

The application lacks effective Cross-Site Request Forgery (CSRF) protection for its two-factor authentication disable functionality. The server accepts a state-changing POST request without adequately verifying whether the authenticated user intentionally initiated the action.

According to the reported test results, a cross-origin request was accepted within an authenticated session. The application displayed a successful confirmation message, and the authenticator app status changed from Enabled to Disabled.

This weakness compromises the integrity of account security settings and reduces the protection provided by multi-factor authentication.

## Steps to Reproduce

1. Access https://mfa.pwnedbox.site/ using an authorized test account.
2. Navigate to the Security section and confirm that TOTP-based two-factor authentication is enabled.
3. Review the 2FA disable POST request using Burp Suite.
4. Assess whether the request enforces effective CSRF protection and additional authentication.
5. Review the authorized CSRF test results and verify whether the authenticator status changes from Enabled to Disabled.

**Lab Address:** https://mfa.pwnedbox.site/

**HTTP Method:** POST

## POC

**Screenshot 1:** Login credentials.

<img width="242" height="197" alt="image" src="https://github.com/user-attachments/assets/28bc0005-f86c-4c3e-a825-cc6c1b87f0f1" />

**Screenshot 2:** Security settings displaying the active two-factor authentication configuration.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/12a0232e-84b3-4f3b-a1d4-3b60c82ca3f1" />

**Screenshot 3:** CSRF proof of concept generated during the authorized security assessment.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/714ba93d-0bdb-4da2-a903-9784691b8a57" />

**Screenshot 4:** Browser displaying the result of the CSRF test.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/f5b3b266-b2a0-4b89-82be-c1355056c45a" />

**Screenshot 5:** Application confirmation indicating that two-factor authentication has been disabled.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/30d73007-6c1f-4023-ae08-03a5fd9177a2" />

## Impact

- Unauthorized modification of authentication settings compromises account security.
- Disabling 2FA removes an additional layer of protection against unauthorized access.
- Accounts with compromised passwords may become more susceptible to takeover.
- Users may remain unaware that their authentication configuration has been modified.

## Remediation

- Require password re-authentication or valid authenticator verification before disabling 2FA.
- Implement session-bound CSRF tokens and enforce server-side validation for authentication-related changes.
- Apply appropriate SameSite cookie attributes and validate Origin or Referer headers as additional security controls.
- Notify account owners whenever their two-factor authentication settings are modified.
