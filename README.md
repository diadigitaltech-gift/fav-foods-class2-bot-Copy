# FAV Foods | Class 2 demonstration website

Independent static HTML/CSS/JavaScript project for the customer care and order-taking bot assignment. No WordPress connection, server, account, external API, payment gateway or database is needed.

## Run it
Open index.html in any modern desktop or mobile browser. All artwork and code are embedded in the single HTML file. This version has illustrative AI-generated food photography, not original FAV product packaging. It uses the public catalogue subset from the FAV Foods knowledge base snapshot compiled 21 December 2026 (19 demo listings). Prices, promotions and availability are not live.

## Test
- Filter the product range or search a flavour. Add two Mango Fruts Chew packs (PKR 250 each).
- Apply FAV10 (10% off), expected total PKR 450.
- Test SWEET50 (PKR 50 off minimum PKR 500) or an invalid coupon.
- Change quantities or remove items and verify subtotals.
- Open the FAV Assistant and try: "show products", "price of mango chews", "add 2 mango chews", "FAV10", "checkout", "delivery", "gelatin".
- Review and confirm a practice order. The receipt is generated in browser memory only; nothing is submitted, no personal data is collected, and no payment is taken.
- Open the file on a narrow mobile screen and test the cart and chatbot.

## Deploy if required
Extract the ZIP and upload index.html plus this README to a new GitHub repository for the assignment. Import that repository into Vercel as a static website (no framework/build step). Do not upload credentials, internal knowledge documents or the existing WordPress plugin to the demo repository. This is an educational demonstration, not a live store.

## Limits
The assistant is deterministic and knowledge-based, with English and common Roman Urdu queries. It is not a generative AI model, has no API key or model training, and cannot observe live stock or delivery charges. The app holds cart/order state only during the browser session. The demo coupons are invented test codes; they are not actual FAV Foods promotional offers. No real orders, notifications, CRM, external API or customer records are produced. Original FAV website is unaffected.

Verification: JavaScript parsed successfully; 15 automated logical checks with DOM doubles passed (catalogue, search, cart, quantities, coupons, knowledge guardrails and practice confirmation). Full browser visual/device/interaction checks could not be run because the local Chromium executable was unavailable. Please check Chrome/Firefox on your PC before submitting.
