## Title
Hacker101 CTF - Race Condition Leading to Duplicate Flag Rewards

## Description
**Affected URL:** https://dropper.pwnedbox.site/

The flag submission mechanism does not adequately prevent concurrent processing of identical submissions. According to the reported test, simultaneous requests for the same valid flag resulted in multiple point allocations rather than a single reward.

This behavior suggests that the duplicate submission check and score update are not performed as a single atomic operation. Consequently, the application may accept repeated submissions before the initial reward has been recorded, compromising the consistency of the scoring mechanism.

## Steps to Reproduce

1. Visit https://dropper.pwnedbox.site/ and authenticate using an authorized test account.
2. Enter a valid flag in the submission form.
3. Capture the POST request to `/submit.php` using Burp Suite Proxy and forward it to Repeater.
4. Reproduce the reported concurrent submission test using the identical requests in parallel.
5. Inspect the dashboard for duplicate rewards and the `Race Triggered` status.

## POC (Proof of Concept)

**Lab Address:** https://dropper.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/submit.php`

**Screenshot 1:** Captured HTTP request containing the flag submission.



**Screenshot 2:** Concurrent submission requests displayed in Burp Suite Repeater.



**Screenshot 3:** Dashboard displaying `10 / 1 points` alongside the `Race Triggered` indicator.



## Impact

- Duplicate reward allocation may artificially increase participant scores.
- Incorrect point totals could distort leaderboard rankings and undermine fair competition.
- Repeated processing of previously submitted flags compromises the integrity of scoring records.

## Remediation

- Enforce a unique database constraint for each participant and flag combination.
- Perform flag validation, submission recording, and point allocation within a single atomic database transaction.
- Implement appropriate transaction locking or idempotent reward processing to prevent duplicate score updates under concurrent requests.
