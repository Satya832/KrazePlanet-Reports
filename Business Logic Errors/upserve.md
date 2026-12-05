## Title
OLO Total price manipulation using negative quantities
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://upserve.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The order placement endpoint at `https://upserve.pwnedbox.site/index.php?action=place-order` accepts a negative item quantity in the checkout request. This allows a customer to alter the order total after the checkout page has calculated a positive amount.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://upserve.pwnedbox.site` and sign in as `satya`.
2. Add NY Cheesecake to the cart and set the quantity to 10. Confirm that the cart subtotal is $65.00.
3. Proceed to checkout, select pickup and the available payment method, and retain the selected 15% tip. The displayed total is $80.11.
4. Enable interception in Burp Suite and click **Place order**. Intercept the `POST` request to `/index.php?action=place-order`.
5. In the JSON order item, change the quantity from `10` to `-10`, leaving the other fields unchanged. The relevant modified fields are:

   ```json
   {
     "name": "NY Cheesecake",
     "price": 650,
     "quantity": -10,
     "total": 6500
   }
   ```

6. Forward the request. The response reports `status: accepted` and a total of `-4989` cents.
7. Open the resulting order page. It displays `-10× NY Cheesecake` and a total charged of **-$49.89**.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows 10 cheesecakes in the cart with a $65.00 subtotal.

<img width="1920" height="966" alt="1" src="https://github.com/user-attachments/assets/b07e6fe8-7084-41f2-8846-afcdca7b294d" />

2. The second screenshot shows the checkout summary and original $80.11 total.

<img width="1920" height="976" alt="2" src="https://github.com/user-attachments/assets/1f6fdc91-7ca6-417e-b775-98c49df2d7c0" />

3. The third screenshot shows the intercepted order request with quantity `10`.

<img width="1920" height="1020" alt="3" src="https://github.com/user-attachments/assets/d0620f2e-3025-45a3-b44a-2c626ccf3708" />

4. The fourth screenshot shows the modified quantity and accepted response with a negative total.

<img width="1920" height="1021" alt="4" src="https://github.com/user-attachments/assets/2e81ead8-ac41-4f16-b9c3-5c4f95b3f40a" />

5. The fifth screenshot shows the placed order and negative amount displayed as charged.

<img width="1920" height="965" alt="5" src="https://github.com/user-attachments/assets/8acda3df-989b-4b79-a10b-1bd8f3082db3" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A customer can submit an order with an invalid negative quantity and cause the application to accept and record a negative order total. This undermines order and payment calculations and can lead to financial and accounting discrepancies.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Validate item quantities as positive integers on the server before accepting an order.
2. Recalculate item totals, tax, tips, and the final amount from trusted server-side data.
3. Reject orders with negative totals or inconsistent item and order values.
4. Verify the amount with the payment provider before marking an order as paid.
5. Add tests for negative, zero, malformed, and altered quantities in checkout requests.
