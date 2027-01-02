---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Announcement Bar Checklist for Free Shipping"
description: "Set up a Shopify announcement bar for free shipping, write clear offer terms, and test what happens when discounts or delivery addresses change at checkout."
publishedOn: "2027-01-02"
updatedOn: "2027-01-02"
category: "Shopify conversion"
author: "Mehul"
coverImage: "/Blogs/shopify-announcement-bar/shipping-banner.svg"
coverImageAlt: "A storefront header links a free shipping promise to the delivery terms"
---

To add a Shopify announcement bar, open **Online Store → Edit theme**, find **Announcement bar** in the sections list or header settings, and add an announcement with a link to your shipping terms. For free shipping, name the delivery service, destination and spending requirement in the bar. Then test the offer with the promo code in your ad.

<figure class="blog-feature-image"><img src="/Blogs/shopify-announcement-bar/shipping-banner.svg" alt="A storefront header links a free shipping promise to the delivery terms" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>Give shoppers enough detail to recognise the offer and a direct route to its conditions.</figcaption></figure>

## Before you edit the Shopify announcement bar

Open the promotion in your admin. Write down the eligible destinations, the minimum spend, the delivery options that qualify and whether a shopper needs a code. Keep that note beside the theme editor. You’ll use it as an answer sheet when you reach checkout.

Check what actually makes shipping free. A store might have a shipping rate priced at zero above a certain spend, or it might apply a free shipping discount to a paid rate. The calculation below follows Shopify’s free shipping **discount** rules. If you use rates set in shipping profiles or an app, run the same carts through checkout and record what your own setup does.

Still deciding how much someone should spend? Use the [free shipping threshold calculation](/blog/free-shipping-threshold) to pick a starting point. Put the carrier cost into the [unit economics calculator](/tools/unit-economics) alongside the product discount. A basket can qualify for the offer and still leave too little to pay for the ad.

## Match the wording to the offer

Start with the version a customer could repeat to a friend. For an illustrative US offer, compare these announcement bar ideas.

| Draft | What the shopper still needs to know |
| --- | --- |
| Free shipping! | Does my order qualify? |
| Free US shipping over $60 | Does exactly $60 count? Is express included? |
| Free US standard shipping at $60+ after discounts | Where can I check destination exceptions? |

Use the last version only if the store actually serves the stated area on those terms. If eligibility varies by postcode, narrow the wording and put the postcode check at the top of the linked page. A shopper who follows a shipping link shouldn’t have to scroll past your returns policy to find the answer.

For a code-only promotion, make room for the code. Drop the greeting or decorative icons first. If you need rotating messages to fit the conditions, shorten the offer instead. Someone who lands halfway through a rotation might see the benefit and leave before the restriction appears.

## Add the message and check it on a phone

Follow [Shopify’s announcement bar instructions](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/common-customizations/add-announcement-banner). In the section, select **Add Announcement**, enter the text, set **Link** to the delivery page and save. To edit an existing message, open its block. Look for **Announcement banner** if your theme uses a different name.

Can’t find either label? Check the theme documentation for header options before adding an app. If an app already draws a strip above the menu, decide which tool will own the message. Otherwise a campaign change can leave the old offer sitting directly above the new one.

Open a product link from the ad on a narrow phone screen. Look at where the sentence wraps. If the amount sits alone on a new line, trim the copy and try again. Tap the message, follow the link back and open the menu. With a sticky announcement bar, scroll far enough for the sticky header to appear and check that you can still close the cart drawer.

## The promo code test

[Shopify’s free shipping discount rules](https://help.shopify.com/en/manual/discounts/discount-types/free-shipping) count product prices after compatible discounts. Taxes don’t help a basket reach the minimum. A gift card used as payment behaves differently from a promo code because it reduces the balance due after discounts.

**Illustrative US example.** The free standard shipping minimum is $60. A customer adds a $64 sweatshirt from an ad offering $8 off. The promotions can combine. That leaves $64 − $8 = $56 in merchandise, so the customer needs another $4 to qualify. A cart message that celebrated free delivery as soon as the sweatshirt went in is now wrong.

<figure class="blog-feature-image"><img src="/Blogs/shopify-announcement-bar/cart-test.svg" alt="A discount moves a US example basket below the shipping minimum" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Illustrative US example. Compare the discounted merchandise amount with the minimum before showing a success message.</figcaption></figure>

Run this checklist with the same eligible address and standard delivery option. The amounts continue the illustrative US example.

- **Below the minimum.** Start at $59. Check that the cart asks for $1 more and checkout still charges for delivery.
- **Exactly at the minimum.** Try $60. If standard shipping is free, the word “over” would have told a qualifying shopper to spend more.
- **After the code.** Apply the $8 discount to the $64 basket. Check the delivery charge, then return to the cart. Does the cart still claim shipping is free?
- **Back above the minimum.** Add a $5 accessory that gets no further discount. Confirm the new $61 subtotal qualifies. Remove it and check that the message changes back.

If the cart can’t see a code entered later at checkout, use conditional wording there. “Free standard shipping at $60+ after discounts” stays accurate throughout this illustrative example. Save “You qualify” for the point where the store knows enough to say so.

## Check destination changes and product page visibility

Switch to an excluded address without changing the basket. Check the header again. Shopify lets you limit a free shipping discount by country, so a global banner can promise something a local checkout won’t deliver.

Repeat the check for every market you advertise in. Use the currency and threshold shown to that shopper. If your theme shares a message across markets with different offers, link to a destination table and keep the shared text general. Put the local amount beside the purchase button wherever you can show it reliably.

[Baymard’s product page research](https://baymard.com/research-articles/avoid-banners-only-free-shipping) found that shoppers could miss free shipping information confined to the header. Cover the bar with your hand. Can you tell from the product page whether adding an accessory would help? If you have to uncover the header to answer, add a short delivery line near the price.

Before the promotion starts, assign someone to remove the message when it ends. Include the product page line, cart text and linked terms in that reminder. Keep a screenshot of the qualifying checkout so the next person changing the offer knows which delivery option to check.

<section class="blog-cta">
  <h2>Check the shipping promise from ad to checkout</h2>
  <p>MlabsGrowth can trace an advertised basket through your Shopify product page, cart and checkout, then revise the messages that conflict with the delivery rate.</p>
  <p><a href="/services/store-conversion">Explore Shopify conversion audits</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- [Shopify Help Center, Adding an announcement bar](https://help.shopify.com/en/manual/online-store/themes/customizing-themes/common-customizations/add-announcement-banner) — accessed January 2, 2027.
- [Shopify Help Center, Free shipping discounts](https://help.shopify.com/en/manual/discounts/discount-types/free-shipping) — accessed January 2, 2027.
- [Baymard Institute, Product Pages: ‘Free Shipping’ Should Not Only Be in a Site-Wide Banner](https://baymard.com/research-articles/avoid-banners-only-free-shipping), published August 22, 2017 — accessed January 2, 2027.
