---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify URL Redirects Not Working? A Launch Checklist"
description: "Shopify URL redirects not working? Check the old path, avoid redirecting live products, and verify where shoppers land from ads and regional links."
publishedOn: "2026-12-24"
updatedOn: "2026-12-24"
category: "Shopify conversion"
author: "Mehul"
coverImage: "/Blogs/shopify-url-redirects-not-working/old-path.svg"
coverImageAlt: "A live product keeps its address while a retired path redirects shoppers"
---

Shopify URL redirects not working? Open the old address before editing the redirect. Shopify only redirects broken paths, so if the old product still loads, change the link in your campaign or retire the page if it genuinely belongs off the store.

<figure class="blog-feature-image"><img src="/Blogs/shopify-url-redirects-not-working/old-path.svg" alt="A live product keeps its address while a retired path redirects shoppers" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>A sold-out product can still have a perfectly valid web address.</figcaption></figure>

Imagine a shopper following a newsletter link for a canvas tote. The natural colour has sold out. You saved a redirect to the tote collection, yet the shopper still sees the original bag and a disabled purchase button. Should you take down the listing?

Start with the next delivery. If more natural totes arrive soon and shoppers can join a restock list, that page still has a job. Sending future newsletter traffic directly to available colours solves the immediate problem while keeping the restock option open.

## Shopify URL redirects not working on a live store

Use the following checks before anyone changes product visibility. Keep a copy of the original link, even if it looks messy. You’ll need it for the final test.

### Copy the link shoppers actually use

Open the delivered email, published ad or storefront menu. Copy the link address before following it. Then follow it and record the final address separately. A campaign tracker might sit between the email and your domain, so the address visible after the page loads can hide the part that went wrong.

Find the first address on your store’s domain. Compare its path with the **Redirect from** field. Watch for a collection prefix, an old spelling of the handle or a language folder. Keep any campaign parameters in your notes and test the plain path separately.

If the navigation item itself has disappeared, follow the [Shopify menu visibility checks](/blog/shopify-menu-not-showing) before changing redirects. A shopper needs a visible link to start the journey.

### Identify what owns the old address

Open the plain path in a private window. According to [Shopify’s URL redirect rules](https://help.shopify.com/en/manual/online-store/menus-and-links/url-redirect), a page that returns a 404 error can qualify for a redirect. An active page wins even when it has nothing available to buy.

| What opens at the old address | What to check before launch |
| --- | --- |
| Sold-out product | Keep it live for restocks or confirm permanent retirement with merchandising. |
| Empty filtered collection | Check whether the last part of the path is a tag. |
| Page missing message | Check the actual response and the saved source path. |
| Unexpected collection | Look for an existing redirect and test from another device. |

A page can look empty and still be valid. Shopify specifically excludes collection tag paths such as `/collections/totes/natural`, even when no products carry that tag. Shopify also reserves paths such as `/collections/all`. For a banner pointing at either address, edit the banner link directly.

## Choose the destination while the old page is still available

Take a screenshot of the old offer. Compare it with the proposed landing page on a phone. Can someone find the advertised size, colour and price without having to search again? If the old offer included a matching pouch, make sure the replacement explains whether the pouch is included.

For a discontinued tote with a direct successor, send shoppers to the replacement product. If the straps, capacity and materials have all changed, a filtered selection with clear product names may be more useful. Avoid dropping shoppers on the homepage and asking them to reconstruct the offer from memory.

[Google Search Central’s redirect guidance](https://developers.google.com/search/docs/crawling-indexing/301-redirects) explains that a permanent redirect signals which address should represent the content in search. That matters when the team plans to bring a seasonal page back. For a short promotion, consider keeping the original address and updating the offer on the page.

<figure class="blog-feature-image"><img src="/Blogs/shopify-url-redirects-not-working/launch-check.svg" alt="Decision tree showing when to edit a campaign or redirect a broken path" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Separate the campaign decision from the decision to retire a product.</figcaption></figure>

### Save the route and record the reversal plan

For an eligible broken path, open **Content → Menus → URL redirects** in Shopify admin. Select **Create URL redirect**. Enter the retired path under **Redirect from** and the intended destination under **Redirect to**. Save it, then reopen the record to check the direction.

For the tote example, the source might be `/products/natural-canvas-tote` and the destination `/collections/canvas-totes`. Use a relative destination for a move within the same domain.

Put the route in your launch notes. Shopify explains that making a hidden collection visible again automatically deletes its redirect. If you hide the collection next season, check that the redirect exists before reusing last season’s email.

## Check the response and the shopping experience

Open your browser’s developer tools, select **Network**, enable **Preserve log** and load the original address. Look at the document requests. [MDN explains that a 301 response](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/301) tells the browser to request the address in the Location header. Compare that address with the destination you saved, then check where the browser finally stops.

If the first move is correct but another request sends shoppers elsewhere, investigate that next address. Rewriting the original rule won’t explain what happened further along. If only your regular browser opens the previous destination, try a fresh device before editing anything. Shopify warns that browsers can cache permanent redirects.

### Repeat the purchase path for each market

Shopify applies a relative redirect within language and market subfolders. In an illustrative Canadian storefront, a shopper starting under `/en-ca/` should stay in that folder when following the relative tote redirect. A market that needs a different collection can have a separate rule for its specific source path.

Check the local assortment too. Select an available colour, add it to the cart and confirm the expected currency and offer. Use the [Shopify conversion audit checklist](/guides/shopify-conversion-audit-checklist) to review the rest of the purchase path.

### Give the campaign owner a clear release decision

Copy this line into the campaign brief and fill it in for every affected market.

**Original link** ___ · **First store path** ___ · **Expected destination** ___ · **Actual destination** ___ · **Item added to cart** ___ · **Owner** ___

Hold the campaign if the destination loads but the promoted item cannot be purchased. For the tote launch, that could mean sending the email to the available colour directly while the store team keeps the natural tote page open for restock requests.

If several campaigns share the same landing page, a [Shopify conversion review](/services/store-conversion) can help identify which links still make promises the page can’t fulfil.

<section class="blog-cta">
  <h2>Check your campaign links before the next send</h2>
  <p>MlabsGrowth can trace your ad and email links through each storefront, flag retired offers and check that shoppers can add the intended item to their cart.</p>
  <p><a href="/services/store-conversion">Request a Shopify landing page review</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Creating and managing URL redirects](https://help.shopify.com/en/manual/online-store/menus-and-links/url-redirect). Accessed December 24, 2026.
- MDN, [301 Moved Permanently](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/301). Updated June 22, 2026. Accessed December 24, 2026.
- Google Search Central, [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects). Accessed December 24, 2026.
