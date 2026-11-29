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

## POC (Proof of Concept)

**HTTP Method:** GET

**Affected Parameter:** `redirect_uri`

### Payload Used

```text
https://bing.com
```

### Crafted URL

```text
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=https://bing.com
```

### Observed Result

The supplied report describes the external callback being accepted during consent and receiving authorization parameters after approval.

**Screenshot 1:** Application landing page displaying the Lichess authentication option.


**Screenshot 2:** Modified authorization request containing an external callback address.


**Screenshot 3:** OAuth consent interface displaying the supplied destination.


**Screenshot 4:** External website reached after authorization, with OAuth parameters in the address bar.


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
