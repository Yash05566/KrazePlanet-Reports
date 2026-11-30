## Title
Omise - Race Condition Allows Duplicate Team Invitations

## Description
**Affected URL:** https://condition.pwnedbox.site/

The team management functionality enables administrators to invite new members and assign permissions. The reported behavior indicates that duplicate invitation checks are not adequately synchronized when concurrent requests are processed.

Multiple identical invitation submissions may be accepted before the application records an existing pending invitation. Consequently, several invitation records can be generated for the same email address within a single team, bypassing the intended duplicate prevention mechanism.

## Steps to Reproduce

1. Open https://condition.pwnedbox.site/ and authenticate using an authorized test account.
2. Access **Team & Access** and select **Invite Member**.
3. Provide a test email address, choose the **Technical** permission, and capture the POST request using Burp Suite.
4. Reproduce the reported concurrent submission behavior using Burp Suite Repeater within the authorized lab.
5. Return to the team management page and check whether duplicate pending invitations exist for the same email address.

## POC (Proof of Concept)

**Lab Address:** https://condition.pwnedbox.site/

**HTTP Method:** POST

**Screenshot 1:** Team invitation form and captured request containing the selected Technical permission.


**Screenshot 2:** Concurrent invitation submissions and their corresponding server responses.


**Screenshot 3:** Team management interface displaying duplicate pending invitations associated with a single email address.


## Impact

- Duplicate invitation records can undermine the consistency of team management data.
- Repeated invitations may create administrative confusion and unnecessary notification traffic.
- The application may fail to enforce its intended invitation restrictions during concurrent operations.

## Remediation

- Enforce a database-level uniqueness constraint for active invitations associated with the same team and normalized email address.
- Process invitation validation and creation within an atomic transaction to prevent concurrency-related inconsistencies.
- Implement server-side idempotency controls so repeated submissions do not generate additional invitation records or notifications.
