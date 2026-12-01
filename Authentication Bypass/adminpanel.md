## Title
Improper Authentication Response Handling in the Administration Portal

## Description
**Affected URL:** https://adminpanel.pwnedbox.site/

The UPS Shipment Administration Portal appears to handle authentication results insecurely within the client interface. According to the supplied test results, an unsuccessful login response was altered during an authorized assessment using Burp Suite. The browser subsequently displayed the administration dashboard despite the original authentication failure.

The reported behavior suggests that the interface may rely on an untrusted authentication status when determining whether administrative content should be displayed. Shipment reports and customer information were reportedly visible following the test. However, access to protected server resources and persistent administrator privileges require separate confirmation before the finding can be classified as a complete account takeover.

## Steps to Reproduce

1. Open https://adminpanel.pwnedbox.site/ within the authorized testing environment.
2. Submit the login form using a test account and capture the unsuccessful authentication response.
3. Review the supplied response manipulation evidence in Burp Suite.
4. Document the resulting administration interface and determine whether protected resources are independently authorized by the server.

**Lab Address:** https://adminpanel.pwnedbox.site/

## POC

**Screenshot 1:** Original login response indicating unsuccessful authentication.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/c9781971-0802-4605-9629-e61fdb14eebd" />

**Screenshot 2:** Altered authentication response captured during the authorized assessment.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/a471c5eb-e2cf-48d0-b854-7b30e1948bad" />

**Screenshot 3:** UPS administration interface displaying shipment-related information following the test.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/2e56880f-61c5-43e1-86f6-1f94aa967b69" />

## Impact

- Improper authentication handling may expose administrative interfaces to unauthorized users.
- Customer records and shipment details could be disclosed if protected resources lack server-side authorization.
- Administrative operations may be compromised if the backend accepts requests without validating privileges.

## Remediation

- Establish authenticated sessions only after successful server-side credential validation.
- Enforce role-based authorization and session validation independently on every protected administrative endpoint.
- Treat browser-side authentication indicators as presentation data rather than proof of identity or privileges.
