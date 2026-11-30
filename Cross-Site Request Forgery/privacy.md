## Title
Cross-Site Request Forgery in Account Deletion Functionality

## Description
**Affected URL:** https://privacy.pwnedbox.site/

The account deletion mechanism appears to lack adequate protection against Cross-Site Request Forgery (CSRF). The application accepts a state-changing POST request without effectively verifying whether the authenticated user intentionally initiated the operation.

A cross-origin form submission may trigger the deletion workflow if the browser includes the active session cookie. According to the reported test, the application processed the request and redirected the browser to the sign-in page. This suggests that the account deletion workflow can be triggered without direct interaction with the account settings interface. Permanent deletion requires additional confirmation.

## Steps to Reproduce

1. Open https://privacy.pwnedbox.site/ and sign in using a disposable, authorized lab account.
2. Navigate to **My Account** and capture the account deletion request using Burp Suite.
3. Review the captured request and the CSRF proof of concept for missing request authenticity controls.
4. Reproduce the reported behavior only within the authorized lab and record the resulting account status.

## POC (Proof of Concept)

**Lab Address:** https://privacy.pwnedbox.site/

**HTTP Method:** POST

**Screenshot 1:** Account management interface alongside the captured deletion request.


**Screenshot 2:** HTML proof of concept generated for the CSRF assessment.


**Screenshot 3:** Proof of concept execution within the authenticated lab session.


**Screenshot 4:** Sign-in interface displayed following the deletion request.


## Impact

- Unauthorized account deletion could disrupt legitimate access to the application.
- If deletion is permanent, associated records, saved addresses, and order history may become unavailable.
- Loss of account information could create financial inconvenience and require additional customer support.

## Remediation

- Require recent authentication and explicit confirmation before processing account deletion.
- Validate unpredictable, session-bound CSRF tokens on all state-changing requests.
- Apply appropriate SameSite cookie settings and validate request origins as additional safeguards.
