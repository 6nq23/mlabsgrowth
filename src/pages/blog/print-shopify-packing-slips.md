---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Print Shopify Packing Slips for Split Orders"
description: "Print Shopify packing slips individually or in bulk, check the quantity in each parcel and fix a template that shows the full order on every shipment."
publishedOn: "2026-12-25"
updatedOn: "2026-12-25"
category: "COD & order operations"
author: "Mehul"
coverImage: "/Blogs/print-shopify-packing-slips/parcel.svg"
coverImageAlt: "A packing slip matches the shirts in an open shipping box"
---

To print Shopify packing slips, open an order in Shopify admin and choose **More actions → Print packing slips**. For a batch, select the orders in **Orders** and choose **Print → Print packing slips**. If an order ships in parts, match each slip to the contents of its parcel before you seal it.

<figure class="blog-feature-image"><img src="/Blogs/print-shopify-packing-slips/parcel.svg" alt="A packing slip matches the shirts in an open shipping box" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>The customer should be able to check the contents of the box that arrived.</figcaption></figure>

## How to print Shopify packing slips in bulk

Start with the parcels ready at your packing station. In Orders, select the matching records and open the print menu. If Shopify offers a choice of fulfillment locations, pick the location handling this batch and continue. Save the output as a PDF if you want to inspect it before sending it to the printer.

The shortcut uses your default packing slip template. Shopify’s [instructions for printing order documents](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/printing-documents) also describe a **Print multiple documents** option. Use that when you need other paperwork alongside the slips. Keep the pick list at the bench. It can combine items across orders, which makes it useful for a trip around the shelves and confusing inside a customer's parcel.

Sort the printout by order reference and then by contents. A repeated reference deserves a look. Shopify can produce a separate slip for each shipment, so discarding what looks like a duplicate could leave a package without its paperwork.

## The shirt that appears twice

**Illustrative example.** A customer orders 3 navy shirts in medium and a cap. The main warehouse has 2 shirts and the cap. A branch will dispatch the remaining shirt. Both locations use a custom packing slip with a single column labelled Quantity.

The warehouse packs its share. The slip says 3 shirts. A packer who reads that as an instruction might pull an extra shirt from another customer's reserved stock. A customer who reads it as a contents list might report a missing item.

Compare the proposed printout with the following illustrative example before anyone adjusts stock.

| Item | Ordered | Main warehouse slip | Branch slip |
| --- | ---: | ---: | ---: |
| Navy shirt, medium | 3 | 2 | 1 |
| Cap | 1 | 1 | Omit |

<figure class="blog-feature-image"><img src="/Blogs/print-shopify-packing-slips/quantities.svg" alt="Three ordered shirts split between a warehouse pair and a branch single" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Illustrative example. Read across the shirt row to reconcile shipments. Read down a parcel column to pack it.</figcaption></figure>

Try the reverse check. Cover the order total and give a colleague just the branch slip. Can they pick the right size and count without opening Shopify? If they need the original order to interpret the paper, change the heading to **In this parcel** and put the variant next to the product name.

The cap is a useful control. A missing cap on the branch slip is correct. A missing cap on the warehouse slip calls for a check of the shipment record before anyone edits the template.

## Where did the extra quantity come from?

Open the relevant fulfillment in Shopify and compare it with the packed goods. If the record itself assigns the entire shirt order to the warehouse, resolve that allocation first. Follow the [Shopify partial fulfillment walkthrough](/blog/shopify-partial-fulfillment) to separate the units leaving now from those still due.

If the shipment record agrees with the box, save a fresh PDF through the native print menu. Compare it with the paper at the bench. A correct PDF alongside an incorrect sheet is a good reason to check for an old print job or a different document from a warehouse app.

When the fresh PDF also shows the full quantity, look at the Shopify packing slip template. Shopify’s [packing slip variable reference](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/packing-slip-variable-reference) explains why a custom design can pass a routine test and still fail on split orders.

- `line_items_in_shipment` supplies the product lines belonging to this shipment.
- `line_item.shipping_quantity` gives the amount of that product being fulfilled in this shipment.
- `line_item.quantity` gives the total product quantity.

A template can select the correct lines and still print the total beside each one. That explains how the cap could disappear correctly from the branch copy while the shirt count stays wrong.

## A small template change you can verify

Copy the current template into a backup before editing. Shopify’s [packing slip customization instructions](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/customizing-packing-slips) place the template in the Documents section of **Settings → Shipping and delivery**. Inspect the quantity cell inside the shipment loop. If it displays the total, use the shipping quantity for the parcel column. Keep any order total under a separate, explicit heading.

Print the split example again and compare it with a complete shipment. Both tests matter. On an order that ships together, the ordered and dispatched quantities agree even when the template uses the wrong field.

If you print on small label stock, check a long variant name on actual paper. A clipped size suffix can make adjacent bins look interchangeable. If you automatically print packing slips through an app, repeat the test through that app before closing the issue.

## Retire the old copies

Put the corrected slip beside the matching parcel and remove superseded sheets from the bench. Leave a short note for the next shift with the order reference, dispatch location, contents and person who checked the replacement. Keep the shipping label attached to its intended box throughout.

If a parcel has already left, check the dispatch record before offering a replacement. Use the [unit economics calculator](/tools/unit-economics) to see how another shipment would affect the order margin. A paper discrepancy alone tells you very little about what went into the box.

<section class="blog-cta">
  <h2>Check a split order from print queue to dispatch</h2>
  <p>MlabsGrowth can trace a split order through your printing and packing workflow and help your team catch quantity mismatches before pickup.</p>
  <p><a href="/services/order-operations">Review your order operations with MlabsGrowth</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Printing order documents](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/printing-documents), accessed December 25, 2026.
- Shopify Help Center, [Packing slip variable reference](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/packing-slip-variable-reference), accessed December 25, 2026.
- Shopify Help Center, [Customizing packing slips](https://help.shopify.com/en/manual/fulfillment/managing-orders/printing-orders/customizing-packing-slips), accessed December 25, 2026.
