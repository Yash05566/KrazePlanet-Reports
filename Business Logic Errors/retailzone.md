## Title
Insufficient Server-Side Price Validation in Shopping Bag

## Description
**Affected URL:** https://retailzone.pwnedbox.site/

The supplied assessment indicates that the shopping bag may accept client-controlled product prices instead of retrieving trusted catalog values. The selected Minimalist Watch is listed at ₹2,999. Further testing is required to establish whether an inconsistent price is accepted for this particular product and retained during checkout.

## Steps to Reproduce

1. Open https://retailzone.pwnedbox.site/ and sign in using an authorized lab account.
2. Navigate to https://retailzone.pwnedbox.site/subdomains/retailzone/product/15 and record the listed price of the Fastrack Minimalist Watch.
3. Review the Add to Bag transaction in Burp Suite, including the reported POST endpoint `/subdomains/retailzone/cart/add`.
4. Assess whether the server independently validates the submitted price against the catalog record for product ID `15`.
5. Compare the resulting shopping bag subtotal with the original catalog price.
6. Within the authorized lab, review the checkout validation results and document whether inconsistent pricing persists in the order record.

## POC (Proof of Concept)

**Lab Address:** https://retailzone.pwnedbox.site/

**Screenshot 1:** Minimalist Watch product listing displaying the original selling price of ₹2,999.


**Screenshot 2:** Captured request and pricing validation test evidence.


**Screenshot 3:** Shopping bag displaying the resulting item subtotal and delivery charges.


**Screenshot 4:** Lab checkout result showing the final recorded order amount, if available.


## Impact

- Incorrect price validation could allow unauthorized reductions in product subtotals.
- Acceptance of inconsistent prices during checkout could lead to revenue losses.
- Discrepancies between catalog prices and order records could undermine transaction integrity.

## Remediation

- Retrieve authoritative prices from server-side catalog records using validated product identifiers.
- Independently calculate subtotals, discounts, shipping charges, and final order amounts on the server.
- Verify payment amounts against the authoritative order total before confirming or fulfilling an order.
