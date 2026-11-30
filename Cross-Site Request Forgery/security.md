## Title
Cross-Site Request Forgery in Account Password Updates

## Description
**Affected URL:** https://security.pwnedbox.site/

The account settings feature appears to lack effective protection against Cross-Site Request Forgery (CSRF) when processing password updates. A request originating outside the application may be accepted as a legitimate account modification if the browser includes an authenticated session cookie.

According to the supplied test results, a Burp Suite-generated CSRF proof of concept produced a successful password update confirmation. This behavior suggests that the application does not adequately verify whether the authenticated user intentionally authorized the password change.

## Steps to Reproduce

1. Open https://security.pwnedbox.site/ and sign in using an authorized test account.
2. Navigate to Account Settings and capture the password update POST request in Burp Suite.
3. Generate a CSRF proof of concept using the engagement tools.
4. Evaluate the generated proof of concept within the authorized test browser session.
5. Check the application response and verify whether the test account password was actually updated.

**Lab Address:** https://security.pwnedbox.site/

**HTTP Method:** POST

## POC

**Screenshot 1:** Login credentials.

<img width="290" height="218" alt="image" src="https://github.com/user-attachments/assets/be524d8b-8fe1-48a6-83e6-7fea751cb071" />

**Screenshot 2:** Captured account password update request in Burp Suite.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/23b7797b-371a-4884-99d7-855e0e0490ee" />

**Screenshot 3:** HTML proof of concept generated for CSRF validation.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/15ba1fa5-30e0-4478-934c-67cfd65596cd" />


**Screenshot 4:** Execution of the proof of concept within the authenticated test session.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/407425a3-3e44-4c70-99dd-ae6051ca3b95" />
<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/2ee1870a-5273-4a6f-a333-f897fbb890d7" />


**Screenshot 5:** Application response indicating a successful password update.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/04876775-8d1f-4cae-abbc-be8c6949fd27" />

## Impact

- Unauthorized password modifications could disrupt legitimate access to affected accounts.
- Account takeover may become possible if an attacker can set a known password and authenticate successfully.
- Missing request authenticity checks weaken the integrity of sensitive account settings.

## Remediation

- Require current-password verification or fresh authentication before accepting password changes.
- Validate unpredictable, session-bound CSRF tokens on every sensitive state-changing request.
- Apply appropriate SameSite cookie attributes and validate request origins as additional protective measures.
