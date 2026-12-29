---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Order Editing for a Size Change Before Shipping"
description: "Use Shopify order editing to swap a size before dispatch, catch changes to the amount due and confirm the warehouse has replaced the original pick list."
publishedOn: "2026-12-29"
updatedOn: "2026-12-29"
category: "COD & order operations"
author: "Mehul"
coverImage: "/Blogs/shopify-order-editing-size-change/size-swap.svg"
coverImageAlt: "A navy shirt changes from medium to large before packing"
---

Shopify order editing lets you change a size on an eligible unfulfilled order by adding the requested variant and removing the original. Pause packing before you edit, check the revised balance and release the parcel only when the packer confirms the new size.

<figure class="blog-feature-image"><img src="/Blogs/shopify-order-editing-size-change/size-swap.svg" alt="A navy shirt changes from medium to large before packing" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>The customer wants the same shirt in a different size. The old picking instructions need to go.</figcaption></figure>

A shopper emails asking for a large instead of a medium. Support makes the change and sends a reassuring reply. Meanwhile, a packer working from a printed list seals the medium in a mailer. Everyone followed the record in front of them. The mistake starts with what support considers finished. Use the following checklist to take a size change from the inbox to the packing bench, including the awkward case where the replacement has the same price but the amount due changes.

## Can the warehouse still stop the parcel?

Find the order through your usual customer verification process. Ask the shopper to confirm the product, colour, current size and requested size. If the order includes matching shirts for different people, ask which ones should stay as ordered. Keep that answer beside the order while you work. Ask whoever controls dispatch to set the parcel aside and acknowledge the request. A label might already be on the bag. Ask the packer to locate it physically and check whether it has left the building.

Shopify’s [considerations for editing orders](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders/considerations) explain why this matters. You can’t remove a fulfilled item or change its quantity, and some fulfillment services don’t support order edits. Check the particular line even if the rest of the order is still open.

If the courier already has the parcel, tell the customer what shipped and explain the available exchange route. If the customer wants to stop the entire purchase, use the [Shopify cancellation and refund decision table](/blog/shopify-cancel-order-vs-refund) before promising money back.

## Shopify order editing at the variant level

Check stock at the location that will pack the replacement. A large sitting in a retail shop across town won’t help a warehouse meet its afternoon collection unless someone can move it in time. Agree on any delay with the shopper before changing the order.

Follow [Shopify’s instructions for editing products in an order](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders/products) in the desktop admin. Open **Orders**, select the order and choose **Edit**. Keep the original line visible while you find its replacement.

- **Add the requested size.** Choose **Product**, search for the shirt, select the correct colour and size, then choose **Done**. If the large is already on the order, increase its existing quantity instead.
- **Remove only what changed.** Remove the medium line if every medium is being replaced. If the customer still wants some mediums, reduce the quantity by the amount being swapped.
- **Read the complete order back.** Compare the total number of shirts with the original request. For a straight swap the count should stay the same. Check the colour again, especially if the product photos look alike.

A note saying “send large” leaves the old variant on the order. Use a note to record the customer’s approval and the warehouse response. Put the actual size in the product line.

## Why did the total change?

Compare the original and revised order side by side before saving. Check the price the customer actually paid for the medium. A discount on that line can make it cheaper than a large with the same catalogue price.

| Check | What to do if it differs |
| --- | --- |
| Discount | Check which items qualify and whether the original offer still applies. |
| Shipping fee | Confirm the service and fee still match the delivery promise. |
| Currency | Compare the amounts in the currency the shopper paid in. |
| Balance | Explain any extra charge and get approval before proceeding. |

For international orders, [Shopify’s currency rules for edits](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders/considerations) distinguish adding a new item from increasing an existing quantity. On an eligible order paid in another currency, a new item uses the current exchange rate. Increasing an existing quantity uses the original rate, as does removing an item. That can explain a difference even when both sizes carry the same store price.

Save the reviewed change. Follow [Shopify’s order editing guidance](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders) to send an updated invoice for an amount due or issue a refund for an overpayment. Record the payment outcome separately.

Sending an invoice leaves you waiting for payment.

For cash on delivery, check the amount on the courier booking against the agreed collection amount. If they differ, get the booking corrected before handing over the bag. Use the [unit economics calculator](/tools/unit-economics) to check how much margin remains if you offer to absorb an extra shipping cost.

<figure class="blog-feature-image"><img src="/Blogs/shopify-order-editing-size-change/release-check.svg" alt="Order details and payment checks converge at a warehouse release decision" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Keep the parcel on hold while either the contents or the collection amount is uncertain.</figcaption></figure>

## A handoff the packer can verify

Replace the old pick list.

If the warehouse uses a separate app, ask the packer to refresh the job and read the variant code from their screen. Compare that code with the tag on the shirt. The same product name can appear on both sizes.

Copy this template into the support ticket and fill it in as each person replies.

> **Order reference** [reference]  
> **Remove** [old variant and quantity]  
> **Pack** [new variant and quantity]  
> **Leave unchanged** [other items]  
> **Payment** [settled, refund reference or agreed amount to collect]  
> **Warehouse confirmation** [tag checked, old list withdrawn, name and time]  
> **Release authorised by** [name and time]

If the warehouse still sees the medium, keep the hold in place. Ask the person managing fulfillment to reconcile the existing job before creating any replacement shipment. Otherwise the original job can remain in the queue alongside the correction.

Once the packer confirms the change, send the shopper a short confirmation naming the final colour, size, payment outcome and expected dispatch date. That gives them a chance to spot a misunderstanding while the parcel is still nearby.

<section class="blog-cta">
  <h2>Check where a size change can get lost</h2>
  <p>MlabsGrowth can trace a change request from your support inbox through Shopify to the packing bench and define who checks the collection amount and releases the parcel.</p>
  <p><a href="/services/order-operations">Review your order operations with MlabsGrowth</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Editing products in an order](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders/products), accessed December 29, 2026.
- Shopify Help Center, [Considerations for editing orders](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders/considerations), accessed December 29, 2026.
- Shopify Help Center, [Editing orders](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders), accessed December 29, 2026.
