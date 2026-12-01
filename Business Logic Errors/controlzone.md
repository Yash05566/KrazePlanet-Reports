## Title
Improper Cart Quantity Validation May Result in Incorrect Order Totals

## Description
**Affected URL:** https://controlzone.pwnedbox.site/

The supplied assessment identifies insufficient validation of product quantities during cart updates. Negative quantities reportedly produce negative subtotals, potentially reducing the overall cart value. The selected product for this assessment is the 8Bitdo Ultimate 2C Wireless Controller, listed at ₹2,795. The behavior for this specific product requires confirmation.

## Steps to Reproduce

1. Open https://controlzone.pwnedbox.site/ using an authorized lab account.
2. Navigate to https://controlzone.pwnedbox.site/product/6 and record the displayed product price.
3. Add the selected controller to the cart and record its initial quantity and subtotal.
4. Review the cart update request to `/cart/update` in Burp Suite and assess the reported quantity validation weakness within the authorized lab.
5. Document whether the server rejects invalid quantities or produces inconsistent cart calculations.
6. Record the resulting cart total and determine whether the discrepancy persists after refreshing the page.

## POC (Proof of Concept)

**Lab Address:** https://controlzone.pwnedbox.site/

**Selected Product:** 8Bitdo Ultimate 2C Wireless Controller

**Product ID:** 6

**Listed Selling Price:** ₹2,795

**Screenshot 1:** Selected controller displaying its original selling price.


**Screenshot 2:** Cart update request captured during quantity validation testing.


**Screenshot 3:** Cart subtotal and quantity displayed following the test.


**Screenshot 4:** Overall cart calculation after the additional product is included.


## Impact

- Invalid quantities could compromise the accuracy of cart subtotals and order calculations.
- Financial losses may occur if inconsistent totals are accepted during checkout.
- Incorrect cart records could affect inventory management and transaction reconciliation.

## Remediation

- Enforce positive integer quantities within permitted stock limits on the server.
- Derive product prices and calculate all subtotals using trusted server-side records.
- Revalidate cart contents and payable amounts before order creation and payment processing.
