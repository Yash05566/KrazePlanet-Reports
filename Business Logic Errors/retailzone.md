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

**Lab Address:** https://retailzone.pwnedbox.site/

## POC (Proof of Concept)

**Screenshot 1:** Minimalist Watch product listing displaying the original selling price of ₹2,999.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/c32630ca-ff3c-4016-89d1-cf1f90fd4e53" />

**Screenshot 2:** Captured request and pricing validation test evidence.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/c1bc2ff7-201e-4fba-9fa9-3cab5fc0922c" />

**Screenshot 3:** Shopping bag displaying the resulting item subtotal and delivery charges.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/99d6bbda-0345-4d04-88d2-70dce6743d1d" />

**Screenshot 4:** Lab checkout result showing the final recorded order amount.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/8cb861b7-0792-4c2a-bcbe-7e4a6de8b064" />

## Impact

- Incorrect price validation could allow unauthorized reductions in product subtotals.
- Acceptance of inconsistent prices during checkout could lead to revenue losses.
- Discrepancies between catalog prices and order records could undermine transaction integrity.

## Remediation

- Retrieve authoritative prices from server-side catalog records using validated product identifiers.
- Independently calculate subtotals, discounts, shipping charges, and final order amounts on the server.
- Verify payment amounts against the authoritative order total before confirming or fulfilling an order.
