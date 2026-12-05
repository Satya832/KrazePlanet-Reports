## Title
An attacker can buy marketplace articles for lower prices as it allows for negative quantity values leading to business loss
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://marketplace.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The bulk purchase endpoint at `https://marketplace.pwnedbox.site/index.php?action=purchases-bulk` accepts a negative quantity for an order item. The negative line-item value is applied against the cost of other items, reducing the amount deducted from the customer's wallet.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1. Visit the lab at `https://marketplace.pwnedbox.site` and sign in as `satya_victim`.
2. Add three **2000 Words** items and one **3000 Words** item to the order builder.
3. Open the order review page. Confirm that the order total is $570 and the wallet balance is $300.
4. Enable interception in Burp Suite and click **Confirm & pay**. Intercept the `POST` request to `/index.php?action=purchases-bulk`.
5. Observe the original JSON request body:

   ```json
   {
     "items": {
       "article_2000": 3,
       "article_3000": 1
     }
   }
   ```

6. Change the `article_3000` quantity to `-2` and forward the request:

   ```json
   {
     "items": {
       "article_2000": 3,
       "article_3000": -2
     }
   }
   ```

7. Observe that the server returns `status: accepted`, a total of `3000` cents, and a remaining balance of `27000` cents.
8. Open the resulting order page. It shows three 2000-word items for $390, a negative 3000-word line item of -$360, and a total charge of $30.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
1. The first screenshot shows the original order review and $300 wallet balance.

<img width="1920" height="967" alt="1" src="https://github.com/user-attachments/assets/90a56e79-0a6b-41ee-8ee1-a2caee2c52b3" />

2. The second screenshot shows the intercepted bulk purchase request with positive quantities.

<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/6cc42615-15d5-4c62-88d1-addb85759c79" />

3. The third screenshot shows the negative quantity and accepted server response.

<img width="1920" height="1022" alt="3" src="https://github.com/user-attachments/assets/187bbc1c-f3b2-4391-aa61-7b832b6f65dd" />

4. The fourth screenshot shows the placed order, reduced charge, and remaining wallet balance.

<img width="1920" height="966" alt="4" src="https://github.com/user-attachments/assets/27a00aa4-6394-4ff7-b20e-263fc0e0deb1" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
A customer can offset the price of legitimate order items by submitting a negative quantity for another item. The demonstrated order recorded $390 of positive-value items while deducting only $30 from the wallet, undermining purchase pricing and causing potential revenue loss.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1. Require each purchased item quantity to be a positive integer within an appropriate range.
2. Reject the entire purchase if any item has an invalid quantity.
3. Calculate line-item prices and the order total on the server using trusted product data.
4. Validate the final total before deducting funds and creating the order.
5. Add tests for negative, zero, malformed, and mixed-sign quantities in bulk purchase requests.
