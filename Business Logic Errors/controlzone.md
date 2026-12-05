## Title
Product Price Parameter Tampering Allows Purchasing Items Below Listed Price
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://controlzone.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The cart update endpoint at `https://controlzone.pwnedbox.site/cart/update` accepts a negative product quantity. The application multiplies that quantity by the product’s unit price, producing a negative subtotal that reduces the overall order total.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://controlzone.pwnedbox.site/` and sign in to a test account.
2. Add one **SCUF Gaming Valor Pro Wireless** controller priced at ₹18,222 and one **Ant Esports MG15 Super Cube Wireless Gamepad** priced at ₹979 to the cart.
3. Configure the browser to use Burp Suite as its proxy. On the cart page, click **Update** for the gamepad and intercept the POST request to `/cart/update`.
4. Modify the request body to set the gamepad quantity to `-18`, retaining the captured CSRF token:

   ```text
   _csrf=<your-csrf-token>&product_id=2&quantity=-18
   ```

5. Forward the modified request and return to the cart. Confirm that the gamepad has a subtotal of **-₹17,622** and the overall total is **₹600**.
6. Proceed to checkout and observe that the negative quantity and reduced total remain in the order summary.
7. Complete the checkout and simulated payment using the lab’s test details.
8. Observe the successful order confirmation, which lists the controller at quantity `1`, the gamepad at quantity `-18`, and the total as ₹600.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. Cart items and intercepted gamepad quantity update request.

<img width="1920" height="966" alt="1" src="https://github.com/user-attachments/assets/8fdff9b2-1abb-4ce8-93b9-29f1c3ad0316" />

2. Cart showing quantity `-18`, a negative subtotal, and a ₹600 total.

<img width="1920" height="966" alt="2" src="https://github.com/user-attachments/assets/60c229ac-4f08-4284-ac71-a92b654161fa" />

3. Checkout showing the negative quantity and reduced total.

<img width="1920" height="969" alt="3" src="https://github.com/user-attachments/assets/53b0b83b-b9cd-4ce0-938c-c49b7386582a" />

4. Simulated payment page showing ₹600 due.

<img width="1920" height="965" alt="4" src="https://github.com/user-attachments/assets/203da518-27bd-4c65-8b8d-3f95d7822511" />

5. Confirmed order showing the negative quantity and simulated payment of ₹600.

<img width="1920" height="898" alt="5" src="https://github.com/user-attachments/assets/15d1d156-fdd2-4826-91f5-15535f053a48" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A customer can use a negative quantity to offset the price of another product and place an order for substantially less than the intended amount. This undermines order pricing and can cause financial loss if such orders are fulfilled.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Validate quantities server-side as positive integers within an appropriate maximum range.
2. Reject negative quantities at cart update, checkout, and order creation.
3. Recalculate order totals from trusted product prices and validated quantities before payment.
4. Reject orders containing invalid line items or inconsistent totals.
5. Add tests for negative, zero, non-integer, and excessively large quantities throughout the purchase flow.
