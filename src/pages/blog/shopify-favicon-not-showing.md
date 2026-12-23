---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Favicon Not Showing? Check Where It Fails"
description: "Shopify favicon not showing in a browser tab, Google, or checkout? Find the right setting, check the live image, and know when to stop editing your theme."
publishedOn: "2026-12-23"
updatedOn: "2026-12-23"
category: "Shopify conversion"
author: "Mehul"
coverImage: "/Blogs/shopify-favicon-not-showing/icon-check.svg"
coverImageAlt: "A yellow diamond appears in a browser tab but disappears from a search result"
---

Shopify favicon not showing after you saved it? Open your public homepage outside the theme editor and check the browser tab. If the icon appears there, leave the theme alone while you check the exact place where it disappears.

<figure class="blog-feature-image"><img src="/Blogs/shopify-favicon-not-showing/icon-check.svg" alt="A yellow diamond appears in a browser tab but disappears from a search result" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>A missing search icon can coexist with a working storefront icon.</figcaption></figure>

A favicon is the small image beside a page title in a browser tab. Imagine a shopper comparing similar jackets across several stores. When they return to their tabs, a distinctive patch of colour can help them pick out your product page. Shrink a detailed wordmark into that space and even a perfectly working image can look like a smudge.

Before changing anything, take a screenshot that includes the address bar and the missing icon. Crop out any personal details. A close-up of a blank globe tells your developer very little. The page address can tell them which settings to check.

## Shopify favicon not showing on the live store

Start with the address you put in your ads. Open it in a desktop browser, follow any redirects and check the product tab. Then open the homepage on the same domain. Keep both tabs open while you work.

If the only place you've checked is the theme editor, pause. [Shopify's favicon instructions](https://help.shopify.com/en/manual/online-store/images/add-favicon) explain that the editor runs inside the admin, so its tab won't show your storefront favicon. If the preview itself won't open, use the [theme editor loading checks](/blog/shopify-theme-editor-not-loading) to isolate that issue separately.

### Check which theme owns the setting

Go to **Online Store → Themes**. Match the domain to the store you just visited. [Shopify's publishing documentation](https://help.shopify.com/en/manual/online-store/themes/managing-themes/publishing-themes) explains how to identify the published theme at the top of the page. A draft can have the right artwork while customers still see the previous design.

Choose **Edit theme** on the published theme. Open **Theme settings** using the gear, then look under **Logo** or **Favicon**. Check the thumbnail in the favicon field itself. A full header logo can look perfect even when that field is empty.

If the field is blank, select your square artwork and save. If you use Starter, check the plan restriction in Shopify's instructions before spending time looking for a missing control. Shopify excludes Starter from this feature.

Leave the editor. Reopen the public address in a different browser or a fresh browser profile. If the new image appears there while your usual tab still shows the old one, close and reopen the old tab. Keep the working file in place while you investigate local browser storage.

### Follow the image from the page to the file

If the public tab is still blank, open the homepage's page source and search for `rel="icon"` or `shortcut icon`. Look at the address in the associated `href` attribute. Open the image in a separate tab, using the storefront domain for a relative path or adding `https:` before an address starting with `//`.

- **The file shows old artwork.** Compare it with the saved thumbnail. Check whether a previous theme customization still points to a fixed image.
- **The file won't open.** Record the failing address and reselect the image in the published theme. Check whether the page now points to a working file.
- **The file looks right.** Compare the product page's icon links with the homepage's. If you find competing links, save them for a theme developer before deleting anything.

A failed text search alone is weak evidence. Themes can format markup differently. Ask the developer to inspect the rendered page head before adding another icon link.

<figure class="blog-feature-image"><img src="/Blogs/shopify-favicon-not-showing/icon-route.svg" alt="Diagnostic paths connect missing icons to theme, search and checkout checks" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Choose the next check from the page where the icon disappears.</figcaption></figure>

## Why is the favicon missing from Google?

Check the hostname printed in the result. [Google's favicon guidelines](https://developers.google.com/search/docs/appearance/favicon-in-search) treat subdomains separately and group language folders under their shared hostname. That distinction matters if your store serves several markets.

For example, suppose a shopper sees the wrong icon for `shop.example.com/fr/products/jacket`. Inspect the homepage at `shop.example.com`. Changing artwork on `www.example.com` could leave the relevant homepage untouched. A French folder on the shop hostname shares its favicon with other folders there.

Check that Googlebot can reach the homepage through its redirects and Googlebot-Image can fetch the icon. A browser loading the picture proves you can see it. Your developer should also check crawler restrictions on the image host.

Size advice can sound contradictory. Shopify says it reduces oversized uploads to **32 × 32 pixels** in its [favicon setup instructions](https://help.shopify.com/en/manual/online-store/images/add-favicon). Google sets a minimum of **8 × 8 pixels** and recommends larger than **48 × 48 pixels** in its [search documentation](https://developers.google.com/search/docs/appearance/favicon-in-search). A square file at Shopify's reduced size clears Google's minimum. Repeatedly uploading larger originals won't resolve a blocked image.

Keep the image address stable. After a correction, use URL Inspection in Search Console to request indexing of the relevant homepage. Google says recrawling can take several days to several weeks and display remains discretionary. Record the request date so a teammate doesn't restart the investigation tomorrow.

## When the icon disappears at checkout

Follow a product from the cart to checkout without submitting an order. If the tab changes only at checkout or customer sign-in, check your plan before opening theme code.

According to [Shopify's checkout and account guidance](https://help.shopify.com/en/manual/online-store/images/add-favicon), these pages require Shopify Plus for a custom favicon. Eligible stores still need to configure it through Checkout Blocks or the Branding API. Saving the storefront icon doesn't carry it through automatically.

On a store without Plus, close the favicon ticket once the public pages work and document the checkout limitation. If the shopper also reports a blank checkout or an unresponsive button, keep that issue open. Use the [Shopify conversion audit checklist](/guides/shopify-conversion-audit-checklist) to verify the purchase path independently.

## A handoff your developer can reproduce

Copy this illustrative ticket and replace the observations with yours.

> The public homepage shows the new yellow diamond in a fresh browser profile. The jacket page from the ad still shows the old circle on the same hostname. Its icon link opens the old image directly. Please compare the product template's head with the homepage and confirm which link supplies the circle.

That gives the developer a working reference, a failing page and a specific difference to investigate. After the repair, revisit the original ad link on the same device. Close the ticket when the affected tab shows the intended artwork and the homepage still works.

<section class="blog-cta">
  <h2>Check the storefront your ads send shoppers to</h2>
  <p>MlabsGrowth can trace a branding mismatch from your ad landing page through checkout and identify which changes belong in your Shopify theme.</p>
  <p><a href="/services/store-conversion">Explore Shopify conversion optimization</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Adding a favicon to your store](https://help.shopify.com/en/manual/online-store/images/add-favicon). Accessed December 23, 2026.
- Shopify Help Center, [Publishing themes](https://help.shopify.com/en/manual/online-store/themes/managing-themes/publishing-themes). Accessed December 23, 2026.
- Google Search Central, [Define a favicon to show in search results](https://developers.google.com/search/docs/appearance/favicon-in-search). Updated October 27, 2026. Accessed December 23, 2026.
