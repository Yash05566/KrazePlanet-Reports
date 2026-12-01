## Title
Repeated Coupon Redemption Due to Missing Server-Side Usage Validation

## Description
**Affected URL:** https://controllers.pwnedbox.site/

The shopping cart appears to permit repeated redemption of the same promotional coupon despite displaying a one-coupon-per-order restriction. According to the supplied assessment, repeated processing of `WELCOME20` resulted in an excessive discount that was reportedly accepted during checkout.

## Steps to Reproduce

1. Visit https://controllers.pwnedbox.site/ and sign in with an authorized lab account.
2. Select a product and review the shopping cart subtotal.
3. Locate the **Coupons & Offers** section and document the stated coupon usage restriction.
4. Review the coupon application request and the recorded responses in Burp Suite.
5. Compare the discount recorded after the initial application with the reported results of seven applications.
6. Document the final cart calculation and review the lab order confirmation to establish whether the discount persisted through checkout.

**Lab Address:** https://controllers.pwnedbox.site/

**Coupon Code:** `WELCOME20`

**Reported Endpoint:** `/subdomains/controllers/cart/apply-coupon`

## POC (Proof of Concept)

**Screenshot 1:** Shopping cart displaying the promotional code and single-coupon restriction.

<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/000b400a-bbd1-43a9-849a-bb901dc02d63" />

**Screenshot 2:** Captured coupon application request and recorded repeated processing in Burp Suite.

<img width="959" height="500" alt="image" src="https://github.com/user-attachments/assets/14ba950d-6955-489b-b225-e2252ed1df33" />

**Screenshot 3:** Cart calculation showing the reported discount against subtotal.

<img width="959" height="468" alt="image" src="https://github.com/user-attachments/assets/15691058-ca7f-4566-85fb-3a777ca2939f" />

**Screenshot 4:** Order Placed.

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/ce5498d4-3db5-4052-a35f-90527a3c6a0b" />

## Impact

- Duplicate coupon processing may permit discounts exceeding the intended promotional allowance.
- Incorrect order calculations could reduce merchant revenue if accepted during payment processing.
- Inconsistent enforcement of promotional rules compromises the integrity of the checkout workflow.

## Remediation

- Enforce the permitted coupon usage count on the server for each order.
- Use atomic redemption operations and idempotent processing to prevent duplicate coupon applications.
- Independently calculate and validate discounts and payable totals against trusted promotional rules before finalizing orders.
