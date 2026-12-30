---
name: set-up-revenue-attribution
description: Link payments to the visits, sources and campaigns that led to them in CrispStats, for Stripe, Paddle, Polar, Lemon Squeezy, Shopify, WooCommerce, RevenueCat and other providers. Use when the user wants to know which marketing brings revenue, or wants to connect payments to CrispStats.
---

# Set up revenue attribution with CrispStats

There are two parts. The code passes an anonymous visitor id into the checkout. The user connects the payment provider in the CrispStats dashboard. What the user says comes before these steps.

1. Check that the CrispStats script is in the project. If not, use the add-website-analytics skill first.
2. Find the payment provider and every place where a checkout starts.
3. Call `get_revenue_setup` with the site and the provider. Its `where` field says where the id goes, and `browserCode` and `checkoutCode` hold the code. Providers differ, and some need no code. If the provider is not supported, say so and stop.
4. Name the checkout files you will change and what changes in them, and go on after the user agrees. For most providers:
   - In the click handler that starts the checkout, read the visitor id with the `browserCode` from the answer. Do not read it while the page renders, and do not ask for it on the server.
   - Send it to the server route that creates the checkout, and put it in the checkout's metadata as `crispstats_visitor_id`. For Stripe subscriptions, put it in the `metadata` of `subscription_data` as well.
   - If the buy button is a plain link to a hosted checkout of Stripe, Lemon Squeezy, Polar or Dodo Payments, add `data-attribute-checkouts` to the script tag instead (`data-attribute-checkouts=""` in JSX). No other code is needed.
5. The checkout must work when the id is undefined. Keep existing metadata and `client_reference_id` as they are.
6. Do not write a webhook for CrispStats and do not report the same payments a second time. Either counts them twice.
7. Give the user the `connect` steps from the answer. They enter the provider's key in the CrispStats dashboard themselves. Never ask for that key, read it or write it anywhere.
8. Verify. The `test` field says whether the provider has a test mode. Ask the user to make a test payment through the deployed site; never make a payment yourself. Then call `list_payments` and look at `source`. "Unknown" means that the id did not reach the checkout: go through step 4 for the path that was used. On a local server and with `data-debug` the id is undefined.

Say these limits:

- Payments made before this change are imported where the provider allows it, but most have no source.
- By default a visitor id lasts one day. Someone who visits on Monday and pays on Thursday counts for Thursday's visit. If the app has sign-in, `window.crispstats?.identify(userId)` with the project's own user id, and the same id as `crispstats_user_id` in the checkout metadata, reach back further. That makes the data personal data under GDPR, so ask first.
