## Title
Open Redirect via the Logout return_url Parameter

## Description
**Affected URL:** https://myshopify.pwnedbox.site/

The logout workflow accepts a user-controlled destination through the `return_url` parameter. The reported redirect chain uses a configured store URL redirect to navigate from the trusted application to an external website.

## Steps to Reproduce

1. In the authorized lab, verify that the store redirect path `/yash` points to `https://example.com`.
2. Open the following logout URL:
   ```text
   https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/yash
   ```
3. Observe the destination selected by the logout workflow.
4. Verify whether the browser ultimately reaches `https://example.com` through the configured redirect.

## POC (Proof of Concept)

**Payload Used:**

```text
https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/yash
```

**Expected Result:** The browser reaches the external destination through the configured redirect chain. Confirm this result independently using the matching lab configuration.

**Screenshot 1:** Aurora storefront and access to the administration area.



**Screenshot 2:** Store redirect configuration mapping `/yash` to `https://example.com`.



**Screenshot 3:** Logout request containing the modified `return_url` value.



**Screenshot 4:** Final browser destination confirming navigation to Example.com.



## Impact

- Trusted application links may be abused to direct users to phishing or malicious websites.
- Such redirects may facilitate social engineering and potential credential or sensitive information disclosure.
- Misleading links originating from a trusted domain may undermine user confidence and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations or validated relative paths over arbitrary return URLs.
- Parse and normalize destination URLs consistently, restrict approved schemes, and use a safe fallback when validation fails.
- Enforce a strict destination allowlist and review downstream redirect configurations to prevent unauthorized external redirect chains.
