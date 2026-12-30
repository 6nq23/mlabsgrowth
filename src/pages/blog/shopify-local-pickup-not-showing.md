---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Local Pickup Not Showing at Checkout?"
description: "Shopify local pickup missing at checkout? Find out whether the store is hidden, the country is wrong or a cart item needs a transfer before pickup."
publishedOn: "2026-12-30"
updatedOn: "2026-12-30"
category: "Shopify conversion"
author: "Mehul"
coverImage: "/Blogs/shopify-local-pickup-not-showing/pickup-counter.svg"
coverImageAlt: "A shopper’s preferred pickup counter sits behind the suggested store"
---

If Shopify local pickup disappears at checkout, check whether the shopper can still select **Pick up**. If they can, open the full store list and check the country. If the option itself is missing, try a physical item you know the shop has on hand, then rebuild the customer’s basket until the option disappears.

<figure class="blog-feature-image"><img src="/Blogs/shopify-local-pickup-not-showing/pickup-counter.svg" alt="A shopper’s preferred pickup counter sits behind the suggested store" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>The store checkout suggests may be different from the one your customer wants.</figcaption></figure>

## Where did Shopify local pickup disappear?

Ask the customer what they can see in the Delivery section. A screenshot cropped to that section is usually enough. Leave names, addresses and payment details out of it.

Suppose a customer wants to collect a lamp on the way home from work. Checkout suggests the shop near their house. The customer writes to support because the branch by the office seems to have disappeared. [Shopify’s checkout display update](https://changelog.shopify.com/posts/updates-to-local-pickup-user-experience-in-checkout) explains why that can happen. When the shopper chooses pickup, checkout shows the nearest location with availability. The full list opens separately. Ask the shopper to open the location selector and look for the branch by name.

If the branch appears, stop there.

Give support the exact wording from your checkout so they can direct the next shopper straight to the list. Changing inventory settings would leave the original confusion intact.

If the shopper expected a driver to bring the lamp to their door, switch to the [local delivery checkout tests](/blog/shopify-local-delivery-not-showing). A customer inside your delivery area can still have trouble collecting an order at a particular counter.

## Check the country before moving stock

A shopper can browse your storefront from abroad and plan to collect a purchase during a trip. They might even have the branch address open on a map. What matters for the list is the country checkout is using.

According to [Shopify’s pickup in store instructions](https://help.shopify.com/en/manual/fulfillment/setup/delivery-methods/pickup-in-store), shoppers see pickup locations in their selected country. Ask them to use **Change my location** and select the country where they intend to collect the order. Keep the basket intact while they do this.

That distinction matters for a Canadian customer collecting in the US, just as it does for someone in Singapore planning to collect in Malaysia. A shared language or a short drive across a border tells you little about which locations checkout will display.

Record the selected country alongside the branch name when you reproduce the issue. Otherwise a support agent testing from the shop may see the right counter immediately and close the ticket while the customer is still stuck.

## Rebuild the basket at the same branch

Return to the lamp. The shopper can now see the office branch on the product page, but the branch disappears when they check out with a matching shade. Keep the country, storefront and checkout path fixed.

Use the exact finish and size from the customer’s cart. Try each item on its own, then put them together. Record the branch by name each time. A visible pickup button could mean another branch can supply the order.

<figure class="blog-feature-image"><img src="/Blogs/shopify-local-pickup-not-showing/basket-test.svg" alt="Lamp and shade tests isolate the item blocking office branch pickup" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Illustrative example. The shade fails even on its own, so check its stock and transfer route first.</figcaption></figure>

| Illustrative basket | Office branch result | What to inspect |
| --- | --- | --- |
| Brass lamp alone | Available | Keep this as the working comparison |
| Linen shade alone | Missing | Check where that shade is stocked |
| Brass lamp and linen shade | Missing | Check whether the shade can reach the branch |
| Brass lamp and cotton shade | Available | Confirm the customer actually wants the alternative |

Under [Shopify’s default pickup rules](https://help.shopify.com/en/manual/fulfillment/setup/delivery-methods/pickup-in-store), the pickup location needs stock for the whole order unless a transfer can cover the shortage. A lamp available downtown and a shade available at the warehouse can both appear in stock online while the customer has nowhere to collect the set.

If each item works separately at the same branch, repeat the test with the requested quantities. A display sample plus a boxed unit may look like plenty on the shelf. Ask staff how many units they can actually release to a customer and compare that with available inventory for the selected variant.

## Give the branch a way to fulfill the order

If even the known working product fails, open **Settings → Shipping and delivery → Additional delivery methods → Pickup in store**. Look for the affected branch. Shopify requires the location to fulfill online orders before it appears on that page. Open the location and confirm that customers can pick up orders there.

If only the linen shade fails, look under **Store transfers** for that pickup location. Is the warehouse an allowed source? Check the excluded collections too. A shade included in a bulky goods collection can be left out of transfers even if the parcel would fit on the regular van.

Talk to the person who runs that van before enabling transfers.

Find out when the branch receives stock and when staff can unpack and inspect it. Set a separate processing time for transfer orders if they take longer. Then repeat the original checkout and read the pickup estimate the shopper sees.

If an app replaces Shopify’s native pickup feature, confirm it supports store transfers before promising that route. For a shop without a reliable transfer service, offer the branch that holds the complete set or ask whether the customer wants the alternative shade.

## When checkout offers to ship the shade

Some stores can offer collection for the lamp and shipping for the shade in the same checkout. Shopify describes [ship and pickup in one order](https://help.shopify.com/en/manual/checkout-settings/ship-and-pickup) as a feature test drive for Plus and Enterprise organizations. Check whether your store has it active before giving customers instructions that depend on it.

On a participating store, inspect which items checkout assigns to each method and check the shipping charge before recommending the split. A shopper collecting on the way home to avoid postage may prefer to wait for a transfer.

Save the original basket and the working alternative in your notes alongside the [Shopify conversion audit checklist](/guides/shopify-conversion-audit-checklist). Include the pickup estimate. After the next stock move, someone on the team should be able to repeat the test and tell a customer when to leave for the shop.

<section class="blog-cta">
  <h2>Trace a missing pickup location through checkout</h2>
  <p>MlabsGrowth can reproduce the shopper’s basket, compare branch availability with checkout and identify where the pickup promise changes.</p>
  <p><a href="/services/store-conversion">Review your Shopify pickup and checkout flow</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Setting up pickup in store for online orders](https://help.shopify.com/en/manual/fulfillment/setup/delivery-methods/pickup-in-store). Accessed December 30, 2026.
- Shopify Changelog, [Updates to local pickup user experience in checkout](https://changelog.shopify.com/posts/updates-to-local-pickup-user-experience-in-checkout). Published April 21, 2026. Accessed December 30, 2026.
- Shopify Help Center, [Ship and pickup in one order in Shopify Checkout](https://help.shopify.com/en/manual/checkout-settings/ship-and-pickup). Accessed December 30, 2026.
