## Title
Improper Authentication Response Handling in the MoMAD Portal

## Description
**Affected URL:** https://mtnbusiness.pwnedbox.site/

The application appears to trust modified login response data when rendering the MoMAD account dashboard. The reported assessment showed account information following an unsuccessful login attempt and response manipulation. Actual server-side account takeover requires further verification.

## Steps to Reproduce

1. Open https://mtnbusiness.pwnedbox.site/ using authorized lab accounts.
2. Review the authentication response associated with `/app/login` using Burp Suite.
3. Document the unsuccessful authentication attempt and compare it with the reported response manipulation results.
4. Record the resulting dashboard state and determine whether the displayed account information corresponds to the authorized test account.
5. Verify whether the server independently enforces authentication and account ownership on protected resources.

## POC (Proof of Concept)

**Lab Address:** https://mtnbusiness.pwnedbox.site/

**Affected Endpoint:** `/app/login`

**Screenshot 1:** Successful authentication response displaying test account information.


**Screenshot 2:** Rejected login attempt with invalid credentials.


**Screenshot 3:** Response data associated with the reported authentication assessment.


**Screenshot 4:** MoMAD dashboard displaying account details, wallet balance and campaign information.


## Impact

- If backend authorization is missing, unauthorized users could gain access to other accounts and their associated resources.
- Exposure of wallet information, campaign records and business details could compromise the confidentiality of customer data.
- Unauthorized account operations may become possible if protected endpoints accept requests without validating the authenticated identity.

## Remediation

- Establish authenticated sessions only after successful server-side credential validation.
- Enforce account ownership and authorization checks independently on every protected endpoint.
- Treat browser-controlled authentication state as untrusted and retrieve sensitive account information only through properly authenticated requests.
