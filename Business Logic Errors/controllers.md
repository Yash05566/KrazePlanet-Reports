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

## POC (Proof of Concept)

**Lab Address:** https://controllers.pwnedbox.site/

**Coupon Code:** `WELCOME20`

**Reported Endpoint:** `/subdomains/controllers/cart/apply-coupon`

**Screenshot 1:** Shopping cart displaying the promotional code and single-coupon restriction.


**Screenshot 2:** Captured coupon application request and recorded repeated processing in Burp Suite.


**Screenshot 3:** Cart calculation showing the reported discount of ₹11,853 against a subtotal of ₹14,999.


**Screenshot 4:** Lab order confirmation documenting the reported acceptance of seven coupon applications.


## Impact

- Duplicate coupon processing may permit discounts exceeding the intended promotional allowance.
- Incorrect order calculations could reduce merchant revenue if accepted during payment processing.
- Inconsistent enforcement of promotional rules compromises the integrity of the checkout workflow.

## Remediation

- Enforce the permitted coupon usage count on the server for each order.
- Use atomic redemption operations and idempotent processing to prevent duplicate coupon applications.
- Independently calculate and validate discounts and payable totals against trusted promotional rules before finalizing orders.
