## Title
Dust - Folder Creation Limit Bypass via Race Condition

## Description
**Affected URL:** https://duststaff.pwnedbox.site/

The folder management functionality is susceptible to a race condition affecting the maximum allowance of 10 folders per user. Concurrent creation requests may be processed before the folder quota is consistently updated, allowing additional folders to be created beyond the intended restriction.

The supplied test results describe successful responses to parallel requests and multiple folders sharing the same name. This behavior suggests that quota validation and folder creation are not performed as a single atomic operation.

## Steps to Reproduce

1. Open https://duststaff.pwnedbox.site/ and authenticate using an authorized test account.
2. Navigate to **Folders** and capture the folder creation request to `/api/folders.php` in Burp Suite.
3. Forward the request to Repeater and submit copies using the parallel request functionality.
4. Review the responses and refresh the folder listing to determine whether the total exceeds the configured limit of 10 folders.

**Lab Address:** https://duststaff.pwnedbox.site/

**Affected Endpoint:** `/api/folders.php`

## POC (Proof of Concept)

**Screenshot 1:** Folder setup interface displaying the name field and save control.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/d9458137-757a-416a-a2cb-0c15d8b924c9" />

**Screenshot 2:** Parallel folder creation requests and successful application responses in Repeater.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/f8aad35a-df7a-4079-bec9-8e44f0e41a3a" />

**Screenshot 3:** Folder directory displaying repeated folder names.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/976b95b5-ef95-4940-ba16-92213c829560" />

## Impact

- Excessive folder creation may increase storage and processing requirements.
- Concurrent submissions could undermine the application's folder quota enforcement.
- Duplicate folder records may introduce inconsistencies and complicate folder management.

## Remediation

- Perform quota verification and folder insertion within the same atomic database transaction, using appropriate locking.
- Apply database uniqueness constraints where duplicate folder names are prohibited by business rules.
- Ensure concurrent requests cannot exceed the configured quota by using synchronized server-side counters or equivalent concurrency-safe controls.
