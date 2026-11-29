## Title
Open Redirect via the Logout return_url Parameter

## Description
**Affected URL:** https://myshopify.pwnedbox.site/

The logout workflow accepts a user-controlled destination through the `return_url` parameter. The reported redirect chain uses a configured store URL redirect to navigate from the trusted application to an external website.

## Steps to Reproduce

1. In the authorized lab, verify that the store redirect path `/yash` points to `https://bing.com`.
2. Open the following logout URL:
   ```text
   https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/yash
   ```
3. Observe the destination selected by the logout workflow.
4. Verify whether the browser ultimately reaches `https://bing.com` through the configured redirect.

## POC (Proof of Concept)

**Payload Used:**

```text
https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/yash
```

**Expected Result:** The browser reaches the external destination through the configured redirect chain. Confirm this result independently using the matching lab configuration.

**Screenshot 1:** Aurora storefront and access to the administration area.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/05640d2a-527b-4b2a-a065-272c2b1d9d96" />

**Screenshot 2:** Store redirect configuration mapping `/yash` to `https://bing.com`.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/77fee583-691b-431e-b97f-5ddaa80c3891" />

**Screenshot 3:** Logout request containing the modified `return_url` value.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/3659d7b0-c706-469d-854a-41ae97428936" />

**Screenshot 4:** Final browser destination confirming navigation to Example.com.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/f0efb0c9-7b81-4f4f-b58c-8974f3e64924" />

## Impact

- Trusted application links may be abused to direct users to phishing or malicious websites.
- Such redirects may facilitate social engineering and potential credential or sensitive information disclosure.
- Misleading links originating from a trusted domain may undermine user confidence and damage the application's reputation.

## Remediation

- Prefer predefined internal destinations or validated relative paths over arbitrary return URLs.
- Parse and normalize destination URLs consistently, restrict approved schemes, and use a safe fallback when validation fails.
- Enforce a strict destination allowlist and review downstream redirect configurations to prevent unauthorized external redirect chains.
