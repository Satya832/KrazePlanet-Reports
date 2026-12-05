## Title
Client-Side Price Manipulation Allows Purchasing Any Product for $1
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://stitchly.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The add-to-cart endpoint at `https://stitchly.pwnedbox.site/index.php?action=add-to-cart` accepts a client-supplied product price. A user can modify the `unit_price_cents` parameter before the request reaches the server, and the altered price is reflected in the cart and completed order.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://stitchly.pwnedbox.site/index.php` and sign in to a test account.
2. Select the **Striped Dress Shirt**, listed at $64.00, and choose size **S**.
3. Configure the browser to use Burp Suite as its proxy. Intercept the request generated when adding the item to the cart.
4. Observe the original POST request to `/index.php?action=add-to-cart`:

   ```text
   product_id=2&unit_price_cents=6400&size=S&qty=1
   ```

5. Change `unit_price_cents` from `6400` to `100` and forward the modified request:

   ```text
   product_id=2&unit_price_cents=100&size=S&qty=1
   ```

6. Open the cart and observe that the shirt is listed at $1.00. The order summary shows a $1.00 subtotal, $8.00 shipping, and a $9.00 total.
7. Proceed through checkout using the lab’s test details. Confirm that the order page lists the shirt at $1.00 and reports a total charge of $9.00.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->

1. Product listing showing the Striped Dress Shirt at $64.00.

<img width="1920" height="965" alt="1" src="https://github.com/user-attachments/assets/8d1fa255-8cc6-464e-8500-b0e553edd243" />

2. Original add-to-cart request containing `unit_price_cents=6400`.

<img width="1920" height="1022" alt="2" src="https://github.com/user-attachments/assets/efc562be-392f-4ef0-a0dc-4cb163a71efd" />

3. Edited request containing `unit_price_cents=100`.

<img width="1920" height="1019" alt="3" src="https://github.com/user-attachments/assets/4195c49c-e9d4-4016-9824-5979266b0f2e" />

4. Cart showing the shirt at $1.00 and a $9.00 total.

<img width="1920" height="970" alt="4" src="https://github.com/user-attachments/assets/2dfd651f-84c3-4152-945c-9e469e7fc0aa" />

5. Order confirmation showing the manipulated item price and total.

<img width="1920" height="962" alt="5" src="https://github.com/user-attachments/assets/7468b3ba-68f5-4946-9836-21d79a0c6a08" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A customer can submit an arbitrary lower price for a product and place an order using that price. This bypasses the store’s intended pricing and can result in financial loss when orders are processed below their listed value.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Retrieve product prices from trusted server-side records using the product identifier instead of accepting prices from the client.
2. Recalculate item prices, discounts, shipping, and order totals on the server before payment and order creation.
3. Validate product identifiers, quantities, and selected variants against server-side catalog data.
4. Reject or ignore client-supplied price fields and log attempts to manipulate pricing.
5. Add tests that modify price parameters and verify that cart and checkout totals remain correct.
