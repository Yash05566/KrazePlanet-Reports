## Title
CSRF in Account Email Update Functionality

## Description
**Affected URL:** https://preferences.pwnedbox.site/

The account settings feature is susceptible to Cross-Site Request Forgery (CSRF) when updating a registered email address. The supplied test results indicate that the application accepts an email update through a POST request without effective verification of the user's intent.

A cross-site form may submit an email change using an existing authenticated session if the browser permits the relevant session cookies to accompany the request. The reported behavior indicates that the registered address can be modified without explicit confirmation from the account owner. This weakness affects the integrity of sensitive account settings.

## Steps to Reproduce

1. Access https://preferences.pwnedbox.site/ using an authorized test account and navigate to Account Settings.
2. Capture the email update POST request in Burp Suite.
3. Review the generated CSRF proof of concept using an email address controlled by the tester.
4. Validate the reported behavior within the authorized test session.
5. Check whether the registered email address has changed without additional confirmation.

**Lab Address:** https://preferences.pwnedbox.site/

**HTTP Method:** POST

## POC

**Screenshot 1:** Login credentials.

<img width="259" height="197" alt="image" src="https://github.com/user-attachments/assets/1c2db01f-2e2a-4a46-9534-d92013e4cf59" />

**Screenshot 2:** Captured email modification request and test account email details.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/1e35657a-650e-407f-a29e-eedb0109ce2c" />

**Screenshot 3:** HTML proof of concept generated for the email update operation.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/ac807294-ad09-4849-8cab-071e3501f06b" />

**Screenshot 4:** CSRF validation performed within in the victim's browser.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/0fa75ace-fbd9-423d-8b72-8c003954864b" />
<img width="959" height="499" alt="image" src="https://github.com/user-attachments/assets/671266a0-a4c6-4657-8828-73edc9ad4fd0" />

**Screenshot 5:** Application confirmation indicating that the registered email was updated.

<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/03946460-08cd-4658-ad62-1330e5180a71" />

## Impact

- Unauthorized email modifications could compromise the integrity of account settings.
- Account recovery could be redirected to an unintended recipient, potentially enabling account takeover depending on the recovery mechanism.
- Legitimate account owners may experience access disruption or account lockout.

## Remediation

- Require re-authentication and verification of the proposed email address before applying sensitive account changes.
- Protect email update requests with unpredictable, session-bound CSRF tokens validated on the server.
- Validate request origins and configure appropriate SameSite session cookie attributes as additional safeguards.
