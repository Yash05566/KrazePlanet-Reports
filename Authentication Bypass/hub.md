## Title
Improper Authentication State Handling in Enterprise Management Console

## Description
**Affected URL:** https://hub.pwnedbox.site/

The application appears to handle authentication results and user roles insecurely within the browser. According to the supplied test results, an unsuccessful login using `admin:admin` returned a JSON response containing `"status": "0"` and an empty user type.

The reported response manipulation caused the browser to display the Enterprise Management Console despite the original authentication failure. This behavior suggests that the frontend may rely on response values when deciding whether to render restricted interfaces. However, displaying an administrator dashboard does not independently establish that the server has issued a valid administrative session or authorized privileged operations.

## Steps to Reproduce

1. Open https://hub.pwnedbox.site/ within the authorized testing environment.
2. Review the unsuccessful login response captured during the reported assessment.
3. Compare the original response with the modified JSON response recorded in the test evidence.
4. Document the resulting dashboard display and distinguish frontend behavior from server-side authorization.

## POC (Proof of Concept)

**Lab Address:** https://hub.pwnedbox.site/

**Screenshot 1:** Login transaction showing the original authentication failure.


**Screenshot 2:** JSON response comparison captured during the authorized assessment.


**Screenshot 3:** Enterprise Management Console rendered following the reported response manipulation.


## Impact

- Improper frontend authentication handling may expose restricted interface elements.
- Sensitive enterprise records could become accessible if backend authorization is also insufficient.
- Unauthorized administrative operations may be possible if privileged endpoints fail to enforce role restrictions.

## Remediation

- Validate credentials and establish authenticated sessions exclusively on the server.
- Enforce server-side role-based access control on every protected endpoint and administrative operation.
- Reject unauthorized requests regardless of browser state, displayed roles, or client-controlled authentication indicators.
