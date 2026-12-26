---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Order Notes Missing? Trace the Request"
description: "Find out why Shopify order notes disappear between the cart and packing bench. Test each checkout route, check the saved order and fix missed gift requests."
publishedOn: "2026-12-26"
updatedOn: "2026-12-26"
category: "Shopify conversion"
author: "Mehul"
coverImage: "/Blogs/shopify-order-notes/shopify-order-notes.svg"
coverImageAlt: "A gift message travels from the cart to an order and a packing card"
---

If Shopify order notes are missing, open the affected order in Shopify admin and check **Notes** before changing your theme. A saved message points to a problem with how the team receives or acts on it. An empty field sends you back to the route the shopper took through the cart.

<figure class="blog-feature-image"><img src="/Blogs/shopify-order-notes/shopify-order-notes.svg" alt="A gift message travels from the cart to an order and a packing card" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>Follow the same words from the customer’s screen to the person packing the parcel.</figcaption></figure>

Imagine a shopper who buys a birthday gift and asks for a handwritten card. The parcel arrives without it. Support can offer to send a card, but the next gift order could go wrong in exactly the same way. Ask the packer to show you the screen or sheet they actually used. Keep that beside the Shopify order while you investigate.

## Where do Shopify order notes belong?

Start with what the buyer was trying to tell you. A customer asking for plain packaging has made a request about the whole parcel. A customer buying matching mugs with different names has given you instructions that belong to specific mugs. Mixing those jobs in a single text box leaves the packer guessing.

[Shopify’s cart note instructions](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/common-customizations/add-order-notes) distinguish the fields by what they describe. Use that distinction to decide where to look for a missing message.

| Customer input | Where to collect it | What to check before packing |
| --- | --- | --- |
| Please wrap the whole order together | Cart note | The request appears in order Notes |
| Which event brought you to the store? | Cart attribute | The answer appears with the extra order details |
| Engrave Noor on the blue mug | Line item property | The name stays beside the blue variant |

For a mixed basket, try removing the blue mug. If Noor’s name still sits in a general message above the remaining products, the team has lost the connection between the name and the item. Fix that before asking staff to interpret more complicated instructions.

## The box never appeared

Open the theme that customers use. In the theme editor, select **Cart** from the page menu, open **Sections** and look under **Template → Subtotal**. Turn on **Enable cart note** and save. Shopify documents this option for its free themes. Check the theme developer’s documentation if your controls differ.

Then put a product in the cart on a phone. Follow the most obvious checkout button. Did you actually land on the page you just edited?

A slide-out cart can offer its own checkout button. A shopper who goes straight from that drawer to payment may never see a field on the full cart page. If you expect to see Shopify checkout order notes on the payment screen, remember where you enabled the box. That setting controls the cart.

Compare the drawer with the full cart using the [cart drawer troubleshooting steps](/blog/shopify-cart-drawer-not-working). If both show the correct items and only the full page shows the note, give shoppers a visible route there. A link labelled **Add a gift message** tells them why to open the cart before paying.

Choose the label carefully. A florist who can include a card but cannot guarantee a delivery time could use **Message for the gift card**. A broad invitation to leave special instructions encourages requests the team might have to decline.

## The customer typed a message but Notes is empty

Use a test order with a distinctive phrase you can recognise at a glance. Coordinate with whoever releases parcels so the test stays out of the shipping queue. Keep the product and device the same while changing the route.

<figure class="blog-feature-image"><img src="/Blogs/shopify-order-notes/note-checks.svg" alt="Decision diagram separating a hidden cart field from a missing saved note and packing issue" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Stop at the earliest point where the words disappear. That determines who should investigate.</figcaption></figure>

Copy this test sheet into the issue you send to your store team. Replace the sample messages with your own and fill each blank from what you observe.

| Route | Sample message | After changing quantity | In order Notes | On packer’s screen |
| --- | --- | --- | --- | --- |
| Full cart | Green ribbon | ___ | ___ | ___ |
| Drawer | Blue ribbon | ___ | ___ | ___ |
| Direct purchase from product page | Field offered? | ___ | ___ | ___ |

Mark a route **no field** if it skips the box entirely. Keep that separate from **text lost**. Someone who never saw a message box had a different experience from someone who watched their words vanish after changing quantity.

If a quantity change clears the text, repeat the purchase without touching quantity. A successful control gives the theme developer a specific action to reproduce. Include the device, theme version, route and the last screen where the words were visible. Use test data in screenshots.

If the message survives until checkout, look at the completed order. [Shopify’s order details documentation](https://help.shopify.com/en/manual/fulfillment/managing-orders/managing-order-details) explains where staff can view and edit Notes. Check whether an app put the text beside the product or in additional details instead. Finding the right words in another field changes the fix. The packing workflow may simply be reading the wrong place.

## The note arrived but the card went missing

Walk through an ordinary pick and pack shift. If a packer works entirely from a printed sheet, a perfect message in admin does little good. Print the test order using the normal template and compare the actual sheet with the saved note. For a warehouse partner, ask for the order as it arrived in their system.

Look for truncation too. Try a gift message with a greeting, a line break and a signature. Losing the signature can leave the recipient wondering who sent the parcel even when the greeting printed correctly.

Keep the buyer’s wording intact. Put internal coordination in [Shopify Timeline comments](https://help.shopify.com/en/manual/shopify-admin/productivity-tools/timeline), which Shopify limits to staff. A useful comment records who checked the message and what remains open. For example, the card is written and the packer is waiting for confirmation of the recipient’s spelling.

Give ambiguous requests a clear owner. If the customer asks for all items wrapped together and stock ships from separate locations, have support confirm the alternative before release. Never let a blank checkbox stand for both a parcel that needs no card and a parcel still waiting for one.

## Retest the route that failed

Run the original journey again with a fresh message. Ask the packer to prepare the card using their usual materials, without telling them the wording. Compare the finished card with the text entered on the phone, including the signature.

Repeat that journey after changing a cart app or publishing a theme. Add it to your [Shopify conversion audit checklist](/guides/shopify-conversion-audit-checklist) so the check follows the shopper beyond the payment button. If shoppers regularly miss the gift option, a [Shopify store conversion review](/services/store-conversion) can identify where the path splits.

<section class="blog-cta">
  <h2>Check the gift message path on mobile</h2>
  <p>MlabsGrowth can trace a gift request through your product page, cart drawer and full cart, then identify where shoppers lose the chance to leave instructions.</p>
  <p><a href="/services/store-conversion">Review your Shopify cart with MlabsGrowth</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Adding order notes to the cart page](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/common-customizations/add-order-notes), accessed December 26, 2026.
- Shopify Help Center, [Viewing and managing order details](https://help.shopify.com/en/manual/fulfillment/managing-orders/managing-order-details), accessed December 26, 2026.
- Shopify Help Center, [Timeline in your Shopify admin](https://help.shopify.com/en/manual/shopify-admin/productivity-tools/timeline), accessed December 26, 2026.
