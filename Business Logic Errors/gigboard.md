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

**Lab Address:** https://gigboard.pwnedbox.site/

## POC (Proof of Concept)

**Screenshot 1:** Subscription upgrade interface advertising the standard seven-day trial.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/1cf697a9-5b15-4ab6-906b-82a57b03310b" />

**Screenshot 2:** Captured trial request showing the reported modified duration of 365 days.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/50ca4ea2-584b-4fb5-a4c4-e9a676c5cf73" />

**Screenshot 3:** Trial activation confirmation and availability of premium Seller Analytics.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/9f8b4d41-bb0a-4b04-80a6-316c1ce5b08b" />

**Screenshot 4:** Dashboard displaying the reported trial expiration date of 01 Dec 2027.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/6267c9e5-cdde-4c17-88e5-9cfac24d6d6a" />

## Impact

- Extended trial entitlements could permit access to paid functionality beyond the intended promotional period.
- Unauthorized subscription extensions may reduce potential subscription revenue.
- Inconsistent entitlement validation undermines the integrity of subscription management and billing policies.

## Remediation

- Determine trial duration from trusted server-side subscription configuration rather than client input.
- Enforce account eligibility and one-time trial restrictions through persistent server-side records.
- Calculate expiration dates on the server and validate active subscription entitlements before granting access to premium endpoints.
