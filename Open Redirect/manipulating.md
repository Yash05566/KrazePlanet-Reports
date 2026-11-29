## Title
Open Redirect via Unvalidated OAuth Callback URL

## Description
**Affected URL:** https://manipulating.pwnedbox.site/

The OAuth authorization endpoint fails to adequately restrict the destination supplied through the `redirect_uri` parameter. An external website can be specified as the callback destination instead of a registered application endpoint.

According to the reported behavior, completing the consent process redirects the browser to the supplied external domain with OAuth authorization parameters. This weakness creates a potential phishing risk and may expose authorization codes to unauthorized recipients.

## Steps to Reproduce

1. Navigate to https://manipulating.pwnedbox.site/.
2. Select **Sign in with Lichess** to initiate authentication.
3. Set the `redirect_uri` parameter to `https://bing.com` in the authorization URL.
4. Inspect the consent page and verify that Bing is displayed as the callback destination.
5. Select **Authorize** using an authorized test account and check whether the browser reaches Bing with `code` and `state` parameters.

### Crafted URL

```text
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=https://bing.com
```

## POC (Proof of Concept)

### Observed Result

The supplied report describes the external callback being accepted during consent and receiving authorization parameters after approval.

**Screenshot 1:** Application landing page displaying the Lichess authentication option.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/8ad399e6-41ec-4161-a8d4-25b014f4dd9f" />

**Screenshot 2:** Modified authorization request containing the external redirect_uri.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/a3c20de3-af5d-47bb-8d45-53eeb8411a67" />

**Screenshot 3:** OAuth consent interface displaying the supplied destination.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/c0e63127-4ad4-4009-b717-bfcb8446c0f1" />

**Screenshot 4:** External website reached after authorization, with OAuth parameters in the address bar.

<img width="959" height="507" alt="image" src="https://github.com/user-attachments/assets/a8bed26a-a6fd-4750-8b0f-a96b5bc820c5" />

## Impact

- Authorization codes may be disclosed to unauthorized external destinations; their potential misuse depends on client authentication, PKCE and other OAuth protections.
- Trusted application links could be abused to support phishing campaigns.
- Users could be redirected to deceptive websites requesting sensitive information.
- Unauthorized redirects may undermine confidence in the authentication workflow.

## Remediation

- Require exact matching against callback URLs registered for each OAuth client.
- Reject unregistered destinations, permissive wildcard matches and ambiguous URL formats.
- Validate the callback before issuing authorization codes or redirecting the browser.
- Enforce PKCE and validate OAuth state and authorization responses securely.
