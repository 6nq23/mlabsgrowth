---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Combine Orders on Shopify Without Losing Track"
description: "Learn when to combine orders on Shopify for shipping, how to record shared tracking and how to check whether a shipping refund leaves any savings."
publishedOn: "2026-12-20"
updatedOn: "2026-12-20"
category: "COD & order operations"
author: "Mehul"
coverImage: "/Blogs/combine-orders-on-shopify/shared-box.svg"
coverImageAlt: "Separate order slips for a scarf and gloves lead to a shared parcel."
---

You can combine orders on Shopify for shipping by packing compatible purchases together and recording the parcel’s tracking on each original order, provided your shipping system supports shared tracking. Keep the sales separate so you can trace payments and returns. Before printing a label, check the delivery promises and price the packed box.

<figure class="blog-feature-image"><img src="/Blogs/combine-orders-on-shopify/shared-box.svg" alt="Separate order slips for a scarf and gloves lead to a shared parcel." width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>The warehouse can share a box while support keeps each purchase visible.</figcaption></figure>

## When to combine orders on Shopify

A customer buys a scarf, comes back for gloves and asks whether you can ship them together. The name and postcode match. Then you notice the scarf is a gift going to an office and the gloves are going home.

Start with the recipient. Compare the full delivery addresses, including the flat, suite or pickup point. Check gift notes and packaging instructions. If the customer wants to change a destination, resolve that request through your usual verification process before you group anything.

Next, find the goods. Can the same packing team reach everything before the earliest promised dispatch? A scarf waiting at the bench and gloves still in transit from a supplier make poor companions. Ship separately if waiting would break a promise.

Finally, find out who controls dispatch. If a fulfilment partner has already accepted the gloves, get confirmation that the separate pick has stopped. A note in your store admin is easy to miss on a warehouse scanner.

## What does the shared parcel actually save?

**Illustrative example for a UK shop.** The customer confirms that both purchases belong at the same address. Each order collected £4 for delivery. Your carrier quotes £3.60 for the scarf and £3.20 for the gloves. Together they fit a mailer that costs £4.50 to send.

| Illustrative UK example | Separate parcels | Shared parcel |
| --- | ---: | ---: |
| Shipping collected | £8.00 | £8.00 |
| Carrier charges | £6.80 | £4.50 |
| Packaging | £0.80 | £0.50 |
| Shipping refund | £0.00 | £4.00 |
| Shipping balance | £0.40 | −£1.00 |

**Illustrative calculation.** The shop saves £2.30 on postage and £0.30 on packaging. Refunding £4 leaves the shop £1.40 worse off than shipping separately. The shipping balance covers only the lines shown above. Labour, fees, taxes and product margin sit outside it.

<figure class="blog-feature-image"><img src="/Blogs/combine-orders-on-shopify/refund.svg" alt="The promised shipping refund exceeds the savings on postage and packaging." width="1600" height="900" loading="lazy" decoding="async"><figcaption>Illustrative UK example. Compare the refund with costs avoided before promising a credit.</figcaption></figure>

If you already promised the refund, honour it. For future requests, use the saving on postage and materials as a starting point for setting a discretionary credit policy. Include extra handling time and check your local obligations before offering terms. The [unit economics calculator](/tools/unit-economics) can help you see how much room the whole sale leaves.

Weigh the packed parcel again if the customer asks for gift wrapping. A rigid gift box can change the carrier quote even when the products weigh very little.

## Keep the original orders easy to find

A [Shopify Community discussion about consolidating shipping](https://community.shopify.com/t/how-can-i-merge-orders-for-a-specific-customer-to-consolidate-shipping/1608) describes the manual approach of copying tracking across orders. Treat that as a merchant workaround. Check whether your carrier integration accepts the same tracking reference across separate fulfilments and whether it sends a dispatch email for each.

Set the purchases aside together and give the packer a slip for each order. Match each picked item to its own slip, then check the contents against the combined list. Keep those slips separate if either purchase has special gift instructions.

Buy the label using the actual packed dimensions, weight and service. For international parcels, confirm that the shipping system includes all contents and their correct values on any required customs paperwork. If it pulls only the scarf from the selected order, stop and correct the declaration before dispatch.

Open each original order. Follow [Shopify’s individual fulfilment instructions](https://help.shopify.com/en/manual/fulfillment/fulfilling-orders/fulfilling-your-own-orders) to select the goods leaving and enter tracking. If anything stays behind, use [Shopify partial fulfillment](/blog/shopify-partial-fulfillment) to keep the outstanding items visible.

Open the tracking link from each record before handing the box over. Both should lead to the parcel on the bench. Check the dispatch queue for a leftover label request too.

## Leave support a usable packing note

Put a note like the following on each purchase. Replace the brackets with the actual references and record the refund status only after checking the payment record.

> Packed with [companion order] under [carrier and tracking]. This order supplied [items]. The companion supplied [items]. Delivery credit [amount and status] belongs to [order reference]. Packed by [name] on [date].

For a shipping-only credit, use [Shopify’s shipping refund instructions](https://help.shopify.com/en/manual/fulfillment/managing-orders/refunding-orders) on the order you selected for the adjustment. Check the refund preview before confirming. Leave the item quantities alone when the customer is keeping the merchandise.

Tell the buyer which items will arrive together. If your system sends separate notifications, explain why the tracking links match. A buyer expecting a second delivery may otherwise report a missing parcel while the gloves are tucked inside the scarf.

## Check the return path before automating

Try a return on paper. The customer keeps the scarf and sends back the gloves. Can a support agent find the gloves purchase, identify the original payment and see whether someone already credited delivery? Give them just the tracking reference to start.

If that exercise stalls, fix the notes or the order lookup before rolling out automatic grouping. For cash on delivery, also confirm that the carrier can collect the correct combined balance and that your team can allocate the remittance across the purchases. Keep shipments separate whenever that reconciliation is uncertain.

<section class="blog-cta">
  <h2>Check your shared parcel workflow before dispatch</h2>
  <p>MlabsGrowth can map how your store groups purchases, records tracking and reconciles delivery credits so the packing team and support can trace each item.</p>
  <p><a href="/services/order-operations">Review your order operations with MlabsGrowth</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- [Shopify Community, How can I merge orders for a specific customer to consolidate shipping?](https://community.shopify.com/t/how-can-i-merge-orders-for-a-specific-customer-to-consolidate-shipping/1608), accessed 2026-12-20.
- [Shopify Help Center, Fulfilling orders individually](https://help.shopify.com/en/manual/fulfillment/fulfilling-orders/fulfilling-your-own-orders), accessed 2026-12-20.
- [Shopify Help Center, Refunding orders](https://help.shopify.com/en/manual/fulfillment/managing-orders/refunding-orders), accessed 2026-12-20.
