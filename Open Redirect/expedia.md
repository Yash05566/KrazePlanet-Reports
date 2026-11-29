## Title
Open Redirect in Expedia Logout Functionality

## Description
**Affected URL:** https://expedia.pwnedbox.site/

**Affected Parameter:** `logout`

The logout mechanism accepts a user-supplied destination without adequate validation. The reported behavior allows the browser to navigate from the trusted application to an external website when the logout parameter is modified.

## Steps to Reproduce
1. Visit https://expedia.pwnedbox.site/ and sign in using an authorized test account.
2. Expand the account menu and select **Sign out**.
3. Identify the `logout` parameter used by the sign-out functionality.
4. Open the following test URL:
   ```text
   https://expedia.pwnedbox.site/?logout=https://www.bing.com
   ```
5. Verify whether the browser navigates to `https://www.bing.com`.

## POC (Proof of Concept)

**Payload Used:**
```text
https://expedia.pwnedbox.site/?logout=https://www.bing.com
```

**Screenshot 1:** Account navigation displaying the sign-out action.

<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/bdee4649-8a74-4d2e-a213-d3a040cefc67" />

**Screenshot 2:** Original logout request containing the `?logout=1` parameter.

<img width="959" height="446" alt="image" src="https://github.com/user-attachments/assets/fd7bfb36-5131-4449-881d-e7ce6d48773d" />

**Screenshot 3:** Modified logout URL specifying an external destination.

<img width="959" height="374" alt="image" src="https://github.com/user-attachments/assets/1a7181e1-0092-4348-8d48-cb703e638033" />

**Screenshot 4:** Browser navigation to Bing confirming the external redirect.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/3f384f87-86dc-4a9a-b71b-9a341fe57217" />

## Impact
- Trusted application links may be abused to direct users to phishing or malicious websites.
- Such redirects could facilitate social engineering and potential credential theft.
- Misleading links associated with the application may undermine user trust and damage its reputation.

## Remediation
- Prefer fixed internal destinations or validated relative paths for logout redirects.
- Parse and normalize destination URLs before checking them against a strict allowlist of approved hosts and schemes.
- Reject unauthorized external destinations and fall back to a safe internal page when validation fails.
