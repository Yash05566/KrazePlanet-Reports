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

## POC (Proof of Concept)

**Lab Address:** https://mfa.pwnedbox.site/

**HTTP Method:** POST

**Screenshot 1:** Security settings displaying the active two-factor authentication configuration.


**Screenshot 2:** CSRF proof of concept generated during the authorized security assessment.


**Screenshot 3:** Browser displaying the result of the CSRF test.


**Screenshot 4:** Application confirmation indicating that two-factor authentication has been disabled.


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
