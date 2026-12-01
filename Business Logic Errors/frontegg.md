## Title
Organization Email Domain Restriction Bypass via Unicode Characters

## Description
**Affected URL:** https://frontegg.pwnedbox.site/

The invitation workflow appears to enforce email domain restrictions inconsistently when Unicode characters are present. According to the reported assessment, an invitation rejected under the organization policy was subsequently accepted after a Unicode character substitution. Successful delivery and access to the organization require further confirmation.

## Steps to Reproduce

1. Open https://frontegg.pwnedbox.site/ using an authorized lab account.
2. Navigate to the **Invite Users** section and review the configured domain restriction.
3. Record the rejection of the baseline invitation involving `yash@yopmail.com`.
4. Compare the baseline result with the reported Unicode-character test involving `ī`.
5. Document the invitation status and determine whether the organization policy is consistently enforced.

## POC (Proof of Concept)

**Lab Address:** https://frontegg.pwnedbox.site/

**Screenshot 1:** Organization security policy displaying the restricted email domain.

<img width="959" height="411" alt="image" src="https://github.com/user-attachments/assets/ec18ff0a-6203-4fb6-a38f-f1b8ae5c47f7" />

**Screenshot 2:** Invitation rejection message produced by the domain validation mechanism.

<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/8fbf9745-c437-497b-869d-5d75e12f6813" />

**Screenshot 3:** email address used during the assessment.

<img width="959" height="404" alt="image" src="https://github.com/user-attachments/assets/baacb5b9-faad-4410-a4e2-ba9e14db7838" />

**Screenshot 4:** Successful invitation notification reported following the Unicode test.

<img width="959" height="499" alt="image" src="https://github.com/user-attachments/assets/1cb7126a-883f-4fab-bc69-51c6d030e860" />

## Impact

- Inconsistent domain validation may weaken organization-level invitation restrictions.
- Unauthorized membership could expose internal resources if the invitation is delivered and successfully redeemed.
- Differences between domain comparison and delivery mechanisms may undermine administrative security policies.

## Remediation

- Parse and canonicalize email domains consistently using appropriate IDNA processing, rejecting invalid domain representations.
- Enforce organization-specific domain policies on the server using canonical domain values.
- Apply consistent validation during invitation creation, delivery, and redemption, and add regression tests covering Unicode domain representations.
