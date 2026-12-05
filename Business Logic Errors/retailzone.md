## Title
Client-Side Price Tampering in Add-to-Cart Lets You Buy Items at Any Price
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://retailzone.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The add-to-cart endpoint at `https://retailzone.pwnedbox.site/subdomains/retailzone/cart/add` accepts a client-supplied `price` parameter. By modifying this parameter in an intercepted request, a signed-in user can change the price used in the shopping bag.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://retailzone.pwnedbox.site` and sign in as `satya_victim`.
2. Open `https://retailzone.pwnedbox.site/subdomains/retailzone/product/16`. Note that the **Silk Scrunchie Set (5-pack)** is priced at ₹399.
3. Enable interception in Burp Suite and click **Add to Bag**.
4. Intercept the `POST` request to `/subdomains/retailzone/cart/add`. The original form body includes the product price:

   ```text
   _csrf=<your-csrf-token>&product_id=16&price=399&size=One+Size
   ```

5. Change the price to a negative value and forward the request:

   ```text
   _csrf=<your-csrf-token>&product_id=16&price=-399&size=One+Size
   ```

6. Open the bag and set the quantity to 10. Observe that the product is displayed at ₹0 with a 100% discount. The subtotal is ₹0 and the total is ₹99 for delivery.
7. Proceed through checkout. The resulting order page shows 10 units of the product with an item total of ₹0 and reports that the order was placed and marked as delivered.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the product page and its listed price of ₹399.

<img width="1920" height="970" alt="1" src="https://github.com/user-attachments/assets/579013b2-ffce-4ac4-b9d0-f7e80abb8931" />

2. The second screenshot shows the original add-to-cart request containing `price=399`.

<img width="1920" height="1018" alt="2" src="https://github.com/user-attachments/assets/5c22beb6-da75-4d73-a6eb-7bb4b566876a" />

3. The third screenshot shows the modified negative price and the redirect response.

<img width="1920" height="1024" alt="3" src="https://github.com/user-attachments/assets/58873d1e-f54c-44c3-bf33-63f8c1db0d0e" />

4. The fourth screenshot shows quantity 10 in the bag, a ₹0 subtotal, and a ₹99 total.

<img width="1920" height="963" alt="4" src="https://github.com/user-attachments/assets/8e6e6eee-1460-49f7-b5b9-8f2dd96807d7" />

5. The fifth screenshot shows the placed order with 10 units and an item total of ₹0.

<img width="1920" height="970" alt="5" src="https://github.com/user-attachments/assets/0d3fa356-43a8-42da-a226-8e3dc6cf13a8" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A customer can manipulate the price used for a product and place an order without paying the listed merchandise price. In the demonstrated order, 10 units were recorded at an item total of ₹0, creating a risk of merchandise and revenue loss.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Retrieve product prices from a trusted server-side catalog instead of accepting prices supplied by the client.
2. Recalculate item prices, discounts, and order totals on the server during cart updates and checkout.
3. Reject invalid price values, including negative prices, and validate product and quantity data.
4. Ensure payment amounts match the server-calculated order total before confirming an order.
5. Add tests for modified, negative, zero, and missing price parameters.
