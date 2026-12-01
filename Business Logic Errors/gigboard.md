## Title
Trial Duration Tampering Allows Unauthorized Extended Pro Access

## Description
**Affected URL:** https://gigboard.pwnedbox.site/

The Pro subscription workflow appears to accept a client-controlled trial duration without enforcing the intended seven-day limit. According to the supplied assessment, a modified trial request resulted in a 365-day subscription trial and access to premium analytics features.

## Steps to Reproduce

1. Open https://gigboard.pwnedbox.site/ using an authorized lab account.
2. Navigate to the Upgrade page and review the advertised seven-day Pro trial.
3. Inspect the recorded POST request to `/upgrade/trial` in Burp Suite and review the trial duration parameter.
4. Compare the original and modified requests from the authorized assessment.
5. Review the resulting subscription status, expiration date, and Seller Analytics availability.
6. Confirm whether the extended entitlement persists in the account after refreshing the dashboard.

## POC (Proof of Concept)

**Lab Address:** https://gigboard.pwnedbox.site/

**Screenshot 1:** Subscription upgrade interface advertising the standard seven-day trial.


**Screenshot 2:** Captured trial request showing the reported modified duration of 365 days.


**Screenshot 3:** Trial activation confirmation and availability of premium Seller Analytics.


**Screenshot 4:** Dashboard displaying the reported trial expiration date of 01 Dec 2027.


## Impact

- Extended trial entitlements could permit access to paid functionality beyond the intended promotional period.
- Unauthorized subscription extensions may reduce potential subscription revenue.
- Inconsistent entitlement validation undermines the integrity of subscription management and billing policies.

## Remediation

- Determine trial duration from trusted server-side subscription configuration rather than client input.
- Enforce account eligibility and one-time trial restrictions through persistent server-side records.
- Calculate expiration dates on the server and validate active subscription entitlements before granting access to premium endpoints.
