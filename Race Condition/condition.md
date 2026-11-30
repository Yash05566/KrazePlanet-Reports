## Title
Omise - Race Condition Allows Duplicate Team Invitations

## Description
**Affected URL:** https://condition.pwnedbox.site/login.php

The team management functionality enables administrators to invite new members and assign permissions. The reported behavior indicates that duplicate invitation checks are not adequately synchronized when concurrent requests are processed.

Multiple identical invitation submissions may be accepted before the application records an existing pending invitation. Consequently, several invitation records can be generated for the same email address within a single team, bypassing the intended duplicate prevention mechanism.

## Steps to Reproduce

1. Open https://condition.pwnedbox.site/login.php and authenticate using an authorized test account.
2. Access **Team & Access** and select **Invite Member**.
3. Provide a test email address, choose the **Technical** permission, and capture the POST request using Burp Suite.
4. Reproduce the reported concurrent submission behavior using Burp Suite Repeater within the authorized lab.
5. Return to the team management page and check whether duplicate pending invitations exist for the same email address.

**Lab Address:** https://condition.pwnedbox.site/login.php

**HTTP Method:** POST

## POC (Proof of Concept)

**Screenshot 1:** Team invitation form and captured request containing the selected Technical permission.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/4e863578-63e1-4497-9e28-880f3a771c17" />

**Screenshot 2:** Concurrent invitation submissions and their corresponding server responses.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/25e7dd05-012a-4b63-95ec-8e4ed37df427" />

**Screenshot 3:** Team management interface displaying duplicate pending invitations associated with a single email address.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/37f5da78-2dcb-4477-b1c2-d378c953d973" />

## Impact

- Duplicate invitation records can undermine the consistency of team management data.
- Repeated invitations may create administrative confusion and unnecessary notification traffic.
- The application may fail to enforce its intended invitation restrictions during concurrent operations.

## Remediation

- Enforce a database-level uniqueness constraint for active invitations associated with the same team and normalized email address.
- Process invitation validation and creation within an atomic transaction to prevent concurrency-related inconsistencies.
- Implement server-side idempotency controls so repeated submissions do not generate additional invitation records or notifications.
