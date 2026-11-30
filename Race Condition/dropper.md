## Title
Hacker101 CTF - Race Condition Leading to Duplicate Flag Rewards

## Description
**Affected URL:** https://dropper.pwnedbox.site/login.php

The flag submission mechanism does not adequately prevent concurrent processing of identical submissions. According to the reported test, simultaneous requests for the same valid flag resulted in multiple point allocations rather than a single reward.

This behavior suggests that the duplicate submission check and score update are not performed as a single atomic operation. Consequently, the application may accept repeated submissions before the initial reward has been recorded, compromising the consistency of the scoring mechanism.

## Steps to Reproduce

1. Visit https://dropper.pwnedbox.site/login.php and authenticate using an authorized test account.
2. Enter a valid flag in the submission form.
3. Capture the POST request to `/submit.php` using Burp Suite Proxy and forward it to Repeater.
4. Reproduce the reported concurrent submission test using the identical requests in parallel.
5. Inspect the dashboard for duplicate rewards and the `Race Triggered` status.

**Lab Address:** https://dropper.pwnedbox.site/login.php

**HTTP Method:** POST

**Affected Endpoint:** `/submit.php`

## POC 

**Screenshot 1:** Captured HTTP request containing the flag submission.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/8edad941-2f71-4467-8056-dd267aff859b" />

**Screenshot 2:** Concurrent submission requests displayed in Burp Suite Repeater.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/4f4ea27e-affe-48fd-8eeb-948aca98d9f8" />

**Screenshot 3:** Dashboard displaying `points` alongside the `Race Triggered` indicator.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/0b8fb315-4689-49bd-b9ee-642cb1a93a0a" />


## Impact

- Duplicate reward allocation may artificially increase participant scores.
- Incorrect point totals could distort leaderboard rankings and undermine fair competition.
- Repeated processing of previously submitted flags compromises the integrity of scoring records.

## Remediation

- Enforce a unique database constraint for each participant and flag combination.
- Perform flag validation, submission recording, and point allocation within a single atomic database transaction.
- Implement appropriate transaction locking or idempotent reward processing to prevent duplicate score updates under concurrent requests.
