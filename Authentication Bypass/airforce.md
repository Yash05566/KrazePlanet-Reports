## Title
Improper Authentication State Handling in Harbor Registry

## Description
**Affected URL:** https://airforce.pwnedbox.site/

The Harbor registry interface appears to accept an altered authentication response from the `/api/v2.0/users/current` endpoint. According to the reported assessment, the dashboard became accessible after an initial `UNAUTHORIZED` response was modified. Actual server-side authentication bypass and unauthorized information disclosure require further confirmation.

## Steps to Reproduce

1. Visit https://airforce.pwnedbox.site/ within the authorized testing environment.
2. Review the unsuccessful authentication response associated with the current-user endpoint using Burp Suite.
3. Compare the original response with the response recorded during the reported authentication-state manipulation test.
4. Document the resulting dashboard presentation and determine whether the displayed information originates from protected server resources or local browser state.
5. Record any independently verified authorization failures using only authorized test data.

**Lab Address:** https://airforce.pwnedbox.site/

**Affected Endpoint:** `/api/v2.0/users/current`

## POC (Proof of Concept)

**Screenshot 1:** Current-user endpoint returning an unauthorized authentication result.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/dca1157f-96c0-4ef0-9ad6-1f95cbb8c6fe" />

**Screenshot 2:** Altered authentication response captured during the assessment.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/ff5194c9-8109-4e38-a62f-8141cc00e457" />

**Screenshot 3:** Harbor registry dashboard displaying project and repository information.

<img width="958" height="506" alt="image" src="https://github.com/user-attachments/assets/aa754b5e-daa2-484e-abee-f5a67cd3ef66" />

## Impact

- Incorrect authentication-state handling may expose restricted interface components to unauthenticated visitors.
- If backend access controls are ineffective, sensitive project details, repository metadata, storage statistics, and user information could be disclosed.
- Unauthorized access to private container repositories or administrative operations could compromise registry confidentiality and integrity if independently confirmed.

## Remediation

- Enforce server-side authentication and permission checks across all protected registry endpoints.
- Establish authenticated sessions only after successful credential validation, without relying on browser-controlled authentication state.
- Apply role-based access control to project information, repository resources, user records, and administrative operations before returning sensitive data.
