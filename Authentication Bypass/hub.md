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

**Lab Address:** https://hub.pwnedbox.site/

## POC

**Screenshot 1:** Login transaction showing the original authentication failure.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/751292a1-d830-4cad-8a75-ca5b5de17273" />

**Screenshot 2:** JSON response comparison captured during the authorized assessment.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/f93c46ed-62ad-4008-893d-9b33970c5ba8" />

**Screenshot 3:** Enterprise Management Console rendered following the reported response manipulation.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/d38556de-2d9f-47dd-a7fa-e4752bfc963c" />

## Impact

- Improper frontend authentication handling may expose restricted interface elements.
- Sensitive enterprise records could become accessible if backend authorization is also insufficient.
- Unauthorized administrative operations may be possible if privileged endpoints fail to enforce role restrictions.

## Remediation

- Validate credentials and establish authenticated sessions exclusively on the server.
- Enforce server-side role-based access control on every protected endpoint and administrative operation.
- Reject unauthorized requests regardless of browser state, displayed roles, or client-controlled authentication indicators.
