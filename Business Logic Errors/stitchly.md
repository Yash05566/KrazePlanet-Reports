## Title
Client-Side Product Price Manipulation in the Shopping Cart

## Description
**Affected URL:** https://stitchly.pwnedbox.site/

The supplied assessment identifies improper handling of client-supplied product prices during cart operations. The selected product, Classic Low-Top Sneakers, is listed at $95.00. The proposed lab assessment examines whether the server accepts an unauthorized unit price of $0.01 instead of the legitimate selling price.

## Steps to Reproduce

1. Open https://stitchly.pwnedbox.site/ using an authorized lab account.
2. Navigate to the Classic Low-Top Sneakers product page and record the displayed selling price of $95.00.
3. Review the Add to Cart POST request in Burp Suite, paying particular attention to the `unit_price_cents` parameter described in the supplied assessment.
4. Document the outcome of the authorized price validation test, including the resulting cart subtotal.
5. Review the lab checkout result to determine whether server-side price validation prevents an incorrect order total.

**Lab Address:** https://stitchly.pwnedbox.site/

**Product URL:** https://stitchly.pwnedbox.site/index.php?action=product&id=13

## POC

**Screenshot 1:** Classic Low-Top Sneakers listed at the original selling price of $95.00.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/91b9704b-0aa4-422b-8dcb-303827e48108" />

**Screenshot 2:** Captured request showing the result of the unit price validation assessment.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/853b2e58-8351-4afd-a27e-e0bb0f4c3557" />

**Screenshot 3:** Shopping cart displaying the resulting product subtotal after the test.

<img width="959" height="365" alt="image" src="https://github.com/user-attachments/assets/6d8f59dc-8273-41fc-813c-57da04dba6d4" />

**Screenshot 4:** Checkout or order confirmation displaying the final calculated amount, if the test succeeds.

<img width="959" height="363" alt="image" src="https://github.com/user-attachments/assets/9866502b-6f92-40d7-8cd6-ed19a5180078" />

## Impact

- Acceptance of unauthorized product prices could result in direct revenue losses.
- Incorrect cart totals may compromise the integrity of order and payment records.
- Repeated exploitation could increase financial exposure if checkout also accepts manipulated prices.

## Remediation

- Retrieve authoritative product prices from trusted server-side records rather than accepting client-supplied amounts.
- Validate product identifiers, quantities, and discount eligibility before calculating subtotals.
- Recalculate the complete order total, including shipping and taxes, before payment authorization.

