## Title
Potential Authentication Bypass Through the View Parameter

## Description
**Affected URL:** https://login.pwnedbox.site/

The MovieXchange application reportedly displays an authenticated dashboard after an unexpected value is supplied through the `view` parameter. The dashboard identifies the user as Guest Operator with the Partner role. This suggests a potential authentication or routing weakness, although SQL injection has not been independently established.

## Steps to Reproduce

1. Open https://login.pwnedbox.site/ in an authorized lab session.
2. Navigate to the Forgot Password page and record the initial application state.
3. Review the reported `view` parameter test and the resulting dashboard response.
4. Check whether the displayed account is Guest Operator (`admin@movieexchange.com`) with the Partner role.
5. Record the visible DCP Catalog and POS Terminals options.
6. Distinguish dashboard visibility from actual server-side access to protected functionality.

## POC (Proof of Concept)

**Lab Address:** https://login.pwnedbox.site/

**Affected Parameter:** `view`

**Screenshot 1:** Forgot Password page before testing the view parameter.


**Screenshot 2:** MovieXchange dashboard showing Guest Operator and the Partner role after the reported test.


## Impact

- Unauthorized dashboard access could expose restricted operational information if the server returns protected data without authentication.
- Improper session validation may allow users to reach functionality intended for authenticated partners.
- Additional administrative or operational impact depends on the permissions enforced by the backend. Dashboard visibility alone does not establish account takeover.

## Remediation

- Require valid server-side sessions and authorization checks for every protected endpoint.
- Restrict routing parameters to explicitly supported values and prevent them from influencing user identity or authentication state.
- Enforce role-based permissions independently of the interface and use parameterized queries wherever database queries process user input.
