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

## POC (Proof of Concept)

**Lab Address:** https://stitchly.pwnedbox.site/

**Product URL:** https://stitchly.pwnedbox.site/index.php?action=product&id=13

**Screenshot 1:** Classic Low-Top Sneakers listed at the original selling price of $95.00.


**Screenshot 2:** Captured request showing the result of the unit price validation assessment.


**Screenshot 3:** Shopping cart displaying the resulting product subtotal after the test.


**Screenshot 4:** Checkout or order confirmation displaying the final calculated amount, if the test succeeds.


## Impact

- Acceptance of unauthorized product prices could result in direct revenue losses.
- Incorrect cart totals may compromise the integrity of order and payment records.
- Repeated exploitation could increase financial exposure if checkout also accepts manipulated prices.

## Remediation

- Retrieve authoritative product prices from trusted server-side records rather than accepting client-supplied amounts.
- Validate product identifiers, quantities, and discount eligibility before calculating subtotals.
- Recalculate the complete order total, including shipping and taxes, before payment authorization.

