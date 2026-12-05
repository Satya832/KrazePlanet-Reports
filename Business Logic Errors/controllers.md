## Title
Coupon Stacking via Request Replay Allows Applying the Same Discount Multiple Times
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://controllers.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The coupon functionality at `https://controllers.pwnedbox.site/subdomains/controllers/cart/apply-coupon` allows the `WELCOME20` coupon to be applied repeatedly to the same cart. The coupon is advertised as providing 20% off a first order, and the cart states that only one coupon can be used per order.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://controllers.pwnedbox.site` and sign in to the `satya_victim` account.
2. Add one **Samsung 990 Pro 2TB NVMe** to the cart and open `https://controllers.pwnedbox.site/subdomains/controllers/cart`.
3. Confirm that the item subtotal is ₹14,999 and that shipping is ₹9,900, giving an initial total of ₹24,899.
4. Enter the advertised coupon code in the coupon field:

   ```text
   WELCOME20
   ```

5. Click **Apply** and use Burp Suite to repeat the coupon application. In the demonstrated test, a Repeater group containing 21 requests was sent using **Send group (parallel)**. Repeat the application as needed and return to the cart.
6. Observe that the cart shows `WELCOME20` as applied with a ₹14,998 discount, despite stating that only one coupon can be used per order. The total is reduced to ₹9,901.
7. Proceed through checkout. The resulting order confirmation shows a successful payment and reports that the coupon was applied 42 times.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the initial cart, the advertised `WELCOME20` coupon, and the total before the discount.

<img width="1920" height="969" alt="1" src="https://github.com/user-attachments/assets/4cd275a4-377d-4fcc-9d24-53eae471c666" />

2. The second screenshot shows the parallel Repeater group and multiple coupon-success messages.

<img width="1920" height="1021" alt="2" src="https://github.com/user-attachments/assets/03b80877-0440-459f-bdd8-7ca1c9fcc6c1" />

3. The third screenshot shows the ₹14,998 coupon discount and reduced cart total.

<img width="1920" height="967" alt="3" src="https://github.com/user-attachments/assets/867f6504-1767-48db-b3ad-dccf581356d1" />

4. The fourth screenshot shows the confirmed order, payment summary, and the lab message reporting 42 coupon applications.

<img width="1919" height="968" alt="4" src="https://github.com/user-attachments/assets/ec1534f3-2fab-4810-8366-f5b0c3fbfc00" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A customer can stack the same coupon beyond its intended 20% discount and place an order at an improperly reduced price. In the demonstrated order, the item price was reduced from ₹14,999 to ₹1 before shipping, causing a substantial loss of intended revenue.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Enforce the one-coupon-per-order rule on the server, including when requests are submitted concurrently.
2. Make coupon eligibility checks and application updates atomic to prevent duplicate applications.
3. Calculate discounts from trusted server-side coupon rules and reject totals that exceed the permitted discount.
4. Revalidate coupon usage and recalculate the order total during checkout.
5. Add tests for repeated and parallel coupon submissions.
