## Title
Phone Verification Status Manipulation Through Client-Side Response Handling

## Description
**Affected URL:** https://mobile.pwnedbox.site/

The phone verification workflow appears to rely on a client-visible response when determining whether the verification interface should display a successful result. According to the supplied test report, submitting an incorrect OTP (`123456`) produced a negative verification response containing `"verify": false`.

The reported assessment used Burp Suite to examine the application's response handling. Following modification of the response to `"verify": true`, the interface reportedly displayed a verified phone number and allowed navigation to the dashboard.

These observations indicate inconsistent handling of verification results at the client level. However, dashboard access alone does not establish that the server permanently recorded the phone number as verified or authorized access to protected resources.

## Steps to Reproduce

1. Open https://mobile.pwnedbox.site/ using an authorized lab account.
2. Review the phone registration and OTP verification workflow.
3. Examine the reported response from `https://mobile.pwnedbox.site/?action=verify` using Burp Suite.
4. Document the difference between the original and modified verification results shown in the supplied evidence.
5. Check whether the displayed verification status persists independently of the modified browser response.

## POC (Proof of Concept)

**Lab Address:** https://mobile.pwnedbox.site/

**Screenshot 1:** Phone verification interface and unsuccessful OTP response.


**Screenshot 2:** Comparison of the original and altered verification response values.


**Screenshot 3:** Dashboard displaying the reported phone verification status.


## Impact

- Misleading verification indicators can undermine confidence in the registration workflow.
- Unverified phone numbers could be accepted if backend authorization depends on client-controlled state.
- Access to restricted functionality may become possible if server-side verification checks are missing.

## Remediation

- Store and enforce verification status exclusively on the server.
- Require verified account state before granting access to protected functionality.
- Enforce OTP expiration, single-use validation and appropriate attempt limits.
