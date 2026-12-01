## Title
Subscription Restriction Bypass in Project Invitation Permissions

## Description
**Affected URL:** https://lovable.pwnedbox.site/

The project-sharing functionality appears to lack adequate server-side enforcement of Pro subscription requirements. According to the reported assessment, modifying the `access_level` field from `write` to `read` causes the invitation link to display View access despite the account not having a Pro subscription.

## Steps to Reproduce

1. Open https://lovable.pwnedbox.site/ and sign in using an authorized non-Pro test account.
2. Navigate to https://lovable.pwnedbox.site/index.php?action=project&id=9 and open the Share Project settings.
3. Check the Invite link dropdown and record the subscription restriction displayed for View access.
4. Review the captured project-sharing request in Burp Suite and document the reported change in the `access_level` field.
5. Compare the resulting permission setting with the original subscription restriction and verify whether the setting persists after refreshing the page.

**Lab Address:** https://lovable.pwnedbox.site/

## POC (Proof of Concept)

**Screenshot 1:** Share Project menu showing the restricted View access option.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/7e164c54-fa29-46aa-885b-de4fc504a8ca" />

**Screenshot 2:** Message showing that View access requires a Pro plan.

<img width="959" height="477" alt="image" src="https://github.com/user-attachments/assets/1b65e694-7926-4a9d-b5aa-a347050b5507" />

**Screenshot 3:** Original request showing `access_level` as `write`.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/9560fe64-33f0-4a33-85bc-a51b52f65cc2" />

**Screenshot 4:** Modified request showing `access_level` as `read`.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/11b68177-1cfb-40a4-a69d-dca747304301" />

**Screenshot 5:** Invite link displaying View access after the reported test.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/5a6d2cfb-8380-43c8-b943-2ceeb9916da1" />

## Impact

- Non-Pro accounts may gain access to project-sharing options reserved for paying subscribers.
- Inconsistent subscription enforcement could undermine the application's premium feature restrictions.
- If the permission change is persisted and enforced by the backend, unauthorized use of paid functionality could affect subscription revenue.

## Remediation

- Verify the authenticated account's subscription entitlement on every project-sharing update.
- Reject permission changes that require an unavailable subscription feature, regardless of the submitted request values.
- Enforce project permissions on the server and test subscription restrictions across all relevant sharing endpoints.
