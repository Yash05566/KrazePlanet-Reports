## Title
Slack - Race Condition Allowing Duplicate Survey Credits

## Description
**Affected URL:** https://race-condition.pwnedbox.site/signup.php

The application offers a $100 credit reward upon completion of the Account Setup Survey. This reward is intended to be granted once per eligible account.

According to the reported test results, concurrent submissions of the same survey were accepted, resulting in multiple credit entries. This behavior suggests that the survey completion check and reward allocation are not adequately synchronized. The application should prevent duplicate rewards regardless of whether submissions arrive sequentially or concurrently.

## Steps to Reproduce

1. Sign in in https://race-condition.pwnedbox.site/ using an authorized test account.
2. Complete the Account Setup Survey and capture the POST request to `/survey.php` using Burp Suite.
3. Review the parallel submission test described in the supplied evidence.
4. Compare the resulting Billing History entries against the intended one-time reward policy.
5. Confirm whether more than one $100 credit was allocated for the same survey.

**Affected Endpoint:** `/survey.php`

**HTTP Method:** POST

## POC

**Screenshot 1:** Survey completion form and captured submission request.

<img width="959" height="504" alt="image" src="https://github.com/user-attachments/assets/e192a22e-b079-4ecb-b359-bf1482205983" />

**Screenshot 2:** Concurrent survey submissions and corresponding server responses.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/615feb21-9f61-4a1b-a756-68328b105946" />

**Screenshot 3:** Billing records containing repeated `Survey completed` entries with `Credited $100` rewards.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/54c38204-7c16-4335-94a2-21a2005d0db5" />


## Impact

- Duplicate rewards could compromise the accuracy of account balances and billing records.
- Unauthorized credit allocation could result in financial losses if the credits are redeemable for paid services.
- Repeated processing of a single eligible survey could undermine the integrity of the reward program.

## Remediation

- Enforce a unique database constraint linking each eligible account to its survey reward.
- Perform eligibility checks and credit allocation within a single atomic transaction, using appropriate concurrency controls.
- Make reward processing idempotent so repeated submissions cannot generate additional credits, and monitor duplicate allocation attempts.
