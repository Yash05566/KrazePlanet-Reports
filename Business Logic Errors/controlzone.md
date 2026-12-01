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

**Lab Address:** https://controlzone.pwnedbox.site/

**Selected Product:** 8Bitdo Ultimate 2C Wireless Controller

## POC (Proof of Concept)

**Product ID:** 6

**Listed Selling Price:** ₹2,795

**Screenshot 1:** Selected controller displaying its original selling price.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/2d6aa1ec-7270-43ac-ace8-9d11abf42f1b" />

**Screenshot 2:** Cart update request captured during quantity validation testing.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/20bd678c-0a5b-4e9b-85ce-4a736313935d" />

**Screenshot 3:** Cart subtotal and quantity displayed following the test.

<img width="959" height="419" alt="image" src="https://github.com/user-attachments/assets/5effe613-0c13-4605-8da1-9324ab7acb76" />

**Screenshot 4:** Overall cart calculation after the additional product is included.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/39d0eace-731d-463a-a6ab-e80359a6eeda" />

**Screenshot 5:** Order placed.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/ad5677b9-6a12-4f29-8599-6d8d9fab3991" />


## Impact

- Invalid quantities could compromise the accuracy of cart subtotals and order calculations.
- Financial losses may occur if inconsistent totals are accepted during checkout.
- Incorrect cart records could affect inventory management and transaction reconciliation.

## Remediation

- Enforce positive integer quantities within permitted stock limits on the server.
- Derive product prices and calculate all subtotals using trusted server-side records.
- Revalidate cart contents and payable amounts before order creation and payment processing.
