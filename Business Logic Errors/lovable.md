## Title
Subscription Restriction Bypass in Project Invitation Permissions

## Description
**Affected URL:** https://lovable.pwnedbox.site/

The project-sharing functionality appears to lack adequate server-side enforcement of Pro subscription requirements. According to the reported assessment, modifying the `access_level` field from `write` to `read` causes the invitation link to display View access despite the account not having a Pro subscription.

## Steps to Reproduce

1. Open https://lovable.pwnedbox.site/ and sign in using an authorized non-Pro test account.
2. Navigate to https://lovable.pwnedbox.site/index.php?action=project&id=3 and open the Share Project settings.
3. Check the Invite link dropdown and record the subscription restriction displayed for View access.
4. Review the captured project-sharing request in Burp Suite and document the reported change in the `access_level` field.
5. Compare the resulting permission setting with the original subscription restriction and verify whether the setting persists after refreshing the page.

## POC (Proof of Concept)

**Lab Address:** https://lovable.pwnedbox.site/

**Screenshot 1:** Share Project menu showing the restricted View access option.


**Screenshot 2:** Message showing that View access requires a Pro plan.


**Screenshot 3:** Original request showing `access_level` as `write`.


**Screenshot 4:** Modified request showing `access_level` as `read`.


**Screenshot 5:** Invite link displaying View access after the reported test.


## Impact

- Non-Pro accounts may gain access to project-sharing options reserved for paying subscribers.
- Inconsistent subscription enforcement could undermine the application's premium feature restrictions.
- If the permission change is persisted and enforced by the backend, unauthorized use of paid functionality could affect subscription revenue.

## Remediation

- Verify the authenticated account's subscription entitlement on every project-sharing update.
- Reject permission changes that require an unavailable subscription feature, regardless of the submitted request values.
- Enforce project permissions on the server and test subscription restrictions across all relevant sharing endpoints.
