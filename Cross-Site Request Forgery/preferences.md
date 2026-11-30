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

## POC (Proof of Concept)

**Lab Address:** https://preferences.pwnedbox.site/

**HTTP Method:** POST

**Screenshot 1:** Captured email modification request and test account email details.


**Screenshot 2:** HTML proof of concept generated for the email update operation.


**Screenshot 3:** CSRF validation performed within the authenticated test session.


**Screenshot 4:** Application confirmation indicating that the registered email was updated.


## Impact

- Unauthorized email modifications could compromise the integrity of account settings.
- Account recovery could be redirected to an unintended recipient, potentially enabling account takeover depending on the recovery mechanism.
- Legitimate account owners may experience access disruption or account lockout.

## Remediation

- Require re-authentication and verification of the proposed email address before applying sensitive account changes.
- Protect email update requests with unpredictable, session-bound CSRF tokens validated on the server.
- Validate request origins and configure appropriate SameSite session cookie attributes as additional safeguards.
