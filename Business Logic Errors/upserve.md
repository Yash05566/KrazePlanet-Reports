## Title
Improper Quantity Validation Allows Negative Order Total Adjustments

## Description
**Affected URL:** https://upserve.pwnedbox.site/

The checkout workflow appears to accept negative item quantities without adequate server-side validation. According to the reported assessment, an invalid Chocolate Brownie and Chocolate Milkshake quantity reduced the order total from $20.57 to -$4.43. This behavior indicates a weakness in the calculation and validation of order amounts.

## Steps to Reproduce

1. Open https://upserve.pwnedbox.site/ and sign in with an authorized lab account.
2. Add BreadPudding and Chocolate Brownie to the cart and review the original checkout total of $20.57.
3. Examine the Place Order request in Burp Suite and identify the item quantity in the JSON body.
4. Review the reported negative quantity test and compare the resulting order receipt with the original checkout amount.
5. Record whether the application accepts an invalid quantity and displays the reported total of -$4.43.

**Lab Address:** https://upserve.pwnedbox.site/

## POC 

**Screenshot 1:** Checkout interface displaying the original payable amount of $20.57 alongside the captured order request.

<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/ebf36c74-0c05-449c-a3b6-9860022f055d" />

**Screenshot 2:** Request evidence showing the invalid Chocolate Brownie quantity and Chocolate Milkshake of `-1`.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/89264573-1615-4ab5-bd1c-6689ebd6d34d" />

**Screenshot 3:** Generated order receipt displaying the negative item quantity and reduced total of -$4.43.

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/38f4ec83-592a-47e7-8784-d71e8fa1bebb" />

## Impact

- Invalid quantities can compromise the accuracy of checkout calculations.
- Acceptance of reduced order amounts during payment could result in revenue losses.
- Negative quantities may introduce inconsistencies into inventory management, sales records, and financial reporting.

## Remediation

- Validate item quantities on the server and enforce positive integer values within permitted limits.
- Derive product prices, taxes, and order totals from trusted server-side records and validated cart contents.
- Reject inconsistent orders before creating order records or initiating payment, and verify the payment amount against the validated total.
