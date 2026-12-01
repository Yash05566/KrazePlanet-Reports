## Title
Improper Quantity Validation Allows Negative Order Total Adjustments

## Description
**Affected URL:** https://upserve.pwnedbox.site/

The checkout workflow appears to accept negative item quantities without adequate server-side validation. According to the reported assessment, an invalid Chocolate Brownie quantity reduced the order total from $17.32 to $3.32. This behavior indicates a weakness in the calculation and validation of order amounts.

## Steps to Reproduce

1. Open https://upserve.pwnedbox.site/ and sign in with an authorized lab account.
2. Add BreadPudding and Chocolate Brownie to the cart and review the original checkout total of $17.32.
3. Examine the Place Order request in Burp Suite and identify the item quantity in the JSON body.
4. Review the reported negative quantity test and compare the resulting order receipt with the original checkout amount.
5. Record whether the application accepts an invalid quantity and displays the reported total of $3.32.

## POC (Proof of Concept)

**Lab Address:** https://upserve.pwnedbox.site/

**Screenshot 1:** Checkout interface displaying the original payable amount of $17.32 alongside the captured order request.


**Screenshot 2:** Request evidence showing the invalid Chocolate Brownie quantity of `-1`.


**Screenshot 3:** Generated order receipt displaying the negative item quantity and reduced total of $3.32.


## Impact

- Invalid quantities can compromise the accuracy of checkout calculations.
- Acceptance of reduced order amounts during payment could result in revenue losses.
- Negative quantities may introduce inconsistencies into inventory management, sales records, and financial reporting.

## Remediation

- Validate item quantities on the server and enforce positive integer values within permitted limits.
- Derive product prices, taxes, and order totals from trusted server-side records and validated cart contents.
- Reject inconsistent orders before creating order records or initiating payment, and verify the payment amount against the validated total.
