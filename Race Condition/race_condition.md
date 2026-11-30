## Title
Slack - Race Condition Allowing Duplicate Survey Credits

## Description
**Affected URL:** https://race-condition.pwnedbox.site/

The application offers a $100 credit reward upon completion of the Account Setup Survey. This reward is intended to be granted once per eligible account.

According to the reported test results, concurrent submissions of the same survey were accepted, resulting in multiple credit entries. This behavior suggests that the survey completion check and reward allocation are not adequately synchronized. The application should prevent duplicate rewards regardless of whether submissions arrive sequentially or concurrently.

## Steps to Reproduce

1. Sign in to the lab using an authorized test account.
2. Complete the Account Setup Survey and capture the POST request to `/survey.php` using Burp Suite.
3. Review the parallel submission test described in the supplied evidence.
4. Compare the resulting Billing History entries against the intended one-time reward policy.
5. Confirm whether more than one $100 credit was allocated for the same survey.

## POC (Proof of Concept)

**Affected Endpoint:** `/survey.php`

**HTTP Method:** POST

**Screenshot 1:** Survey completion form and captured submission request.



**Screenshot 2:** Concurrent survey submissions and corresponding server responses.



**Screenshot 3:** Billing records containing repeated `Survey completed` entries with `Credited $100` rewards.



## Impact

- Duplicate rewards could compromise the accuracy of account balances and billing records.
- Unauthorized credit allocation could result in financial losses if the credits are redeemable for paid services.
- Repeated processing of a single eligible survey could undermine the integrity of the reward program.

## Remediation

- Enforce a unique database constraint linking each eligible account to its survey reward.
- Perform eligibility checks and credit allocation within a single atomic transaction, using appropriate concurrency controls.
- Make reward processing idempotent so repeated submissions cannot generate additional credits, and monitor duplicate allocation attempts.
