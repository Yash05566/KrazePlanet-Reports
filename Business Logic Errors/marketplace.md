## Title
Improper Quantity Validation in Marketplace Order Calculations

## Description
**Affected URL:** https://marketplace.pwnedbox.site/

ContentForge reportedly accepts negative article quantities during order processing. This may reduce the payable amount below the legitimate purchase total. The selected order contains two article packages with a combined price of $170.00. The modified order result requires confirmation through authorized lab testing.

## Steps to Reproduce

1. Open https://marketplace.pwnedbox.site/ and sign in using an authorized test account.
2. Add the **1500 Words ($100.00)** and **1000 Words ($70.00)** packages to the order builder.
3. Navigate to the order review page and record the original total of $170.00.
4. Review the purchase request in Burp Suite and assess whether the server rejects invalid quantities during the authorized negative-quantity test.
5. Compare the resulting order record and wallet balance against the original values. Record the actual outcome without assuming that a displayed total represents a completed transaction.

**Lab Address:** https://marketplace.pwnedbox.site/

## POC (Proof of Concept)

**Screenshot 1:** Order review interface displaying both article packages and the original $170.00 total.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/57a41b97-e029-413b-80a0-094cf300272b" />

**Screenshot 2:** Captured request demonstrating the quantity validation assessment.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/f6e68d83-2345-48f4-af77-e3eb567c1904" />

**Screenshot 3:** Resulting order status, calculated total, and wallet balance following the test.

<img width="959" height="407" alt="image" src="https://github.com/user-attachments/assets/ca55f9e1-6536-4831-804c-84c3a5578892" />


## Impact

- Acceptance of invalid quantities could reduce legitimate service charges and cause revenue losses.
- Incorrect transaction calculations may compromise wallet accounting and purchase records.
- Inconsistent order quantities could disrupt service fulfillment and financial reconciliation.

## Remediation

- Validate quantities as positive integers within permitted limits on the server.
- Derive package prices and purchase totals from trusted server-side records.
- Reject invalid order contents before creating transactions or deducting wallet funds, and enforce consistent accounting through atomic transaction processing.
