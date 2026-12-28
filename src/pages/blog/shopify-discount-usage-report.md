---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Discount Usage Report Without Double Counting"
description: "Use the Shopify discount usage report to track code redemptions by day, spot overlapping offers and reconcile campaign sales with individual orders."
publishedOn: "2026-12-21"
updatedOn: "2026-12-21"
category: "Ecommerce profit & finance"
author: "Mehul"
coverImage: "/Blogs/shopify-discount-usage-report/overlap.svg"
coverImageAlt: "A single shopping bag connects to a welcome code and a bundle discount"
---

To find the Shopify discount usage report, open Analytics in Shopify admin, select Reports and search for **Sales by discount codes**. Use the discount rows to see which offers shoppers used. For a campaign order count, collect the matching order IDs and count each distinct ID once, even when the shopper qualified for several offers.

<figure class="blog-feature-image"><img src="/Blogs/shopify-discount-usage-report/overlap.svg" alt="A single shopping bag connects to a welcome code and a bundle discount" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>A shopper can enter a welcome code while a bundle offer applies automatically.</figcaption></figure>

## Reading the Shopify discount usage report

Start with the question someone will ask when you send the figures. A creator wants to know how often buyers used their code. Your merchandising lead wants to know how many orders included any promotion. Those totals can differ even if everyone picked the same dates.

Shopify’s [sales report definitions](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/sales-report) explain why. The report groups sales by discount name, including automatic offers. An order can appear under every discount applied to it. The sales value covers only the line items affected by that discount.

Imagine a shopper buys a jacket and a full-price scarf. The welcome code applies only to the jacket. If you compare the sales beside that code with the whole basket, the scarf creates a gap. Check which products qualified before you spend time looking for missing orders.

## Set the date and identify the offer

Choose the campaign dates and record the store time zone next to them. For a daily count, group by day if your report editor offers that option. Otherwise, select each day separately and save the result with its date. Use the same date boundary throughout, especially when a creator posts late in the evening in another country.

Look at **Discount method** before you filter. A typed code belongs in the Discount code field. For an automatic promotion, look for Automatic discount title. If the team reused a familiar campaign name, compare the Discount ID against the ID in the discount’s admin URL.

Keep a copy of the exact code, too. A promotion called Spring Launch in your calendar might have separate codes for email subscribers and creator traffic. Decide which belong in the campaign before you total anything.

If a code has no activity, try an eligible basket. The [discount code checkout test](/blog/shopify-discount-code-not-working) helps separate a date or eligibility problem from a reporting question.

## Which orders used more than one offer?

Check **Other discounts** beside the named discount. Shopify defines that field as the value of additional discounts on the same orders. Treat it as a signal to inspect the baskets. Adding it to each row’s Discount amount can count the same saving again.

Open a matching order and compare its discount labels with the combination settings on the offers. Shopify’s [rules for combining discounts](https://help.shopify.com/en/manual/discounts/discount-combinations) explain when product, order and shipping offers can apply together. Pay particular attention to any automatic promotion that was running before the campaign started.

For a small campaign, you can check the matching orders manually. For larger campaigns, include the order ID in the report detail if available, or use an order-level export that preserves the applied discounts. Inspect a known mixed basket first. If the file drops the automatic offer, it cannot tell you how often that offer overlapped with a code.

<figure class="blog-feature-image"><img src="/Blogs/shopify-discount-usage-report/order-ids.svg" alt="Discount rows with repeated order references collapse into distinct campaign orders" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Illustrative example. Keep repeated references for offer analysis and remove duplicates in a separate campaign list.</figcaption></figure>

## Build a daily tally you can audit

Make a working sheet with columns for order date, order ID, discount name, method and campaign. Keep the original export in a separate tab so you can trace any surprising total back to its source.

**Illustrative example.** Order A used WELCOME and an automatic set discount. Order B used WELCOME alone. Order C used only the set discount. Both offers belong to the same campaign.

| Illustrative question | References to keep | Result |
| --- | --- | --- |
| How many orders used WELCOME? | A, B | 2 |
| How many received the set discount? | A, C | 2 |
| How many received both? | A | 1 |
| How many distinct orders participated? | A, B, C | 3 |

To reproduce the tally, filter to the campaign and copy the order date, order ID and discount name into a fresh tab. Remove duplicates using the order ID and discount name together. That protects the offer count when a file repeats the code across product lines.

Now duplicate that tab. Remove duplicates using only the order ID and group the remaining rows by order date. Keep the offer tab intact. You’ll need it if a partner asks which orders carried their code.

## Reconcile the money before renewing a promotion

Pick a basket from the overlap group. Mark each eligible product, record the saving attached to each offer and check whether shipping was discounted separately. Then compare the merchandise total with Shopify’s [finance report definitions](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/finances-report). Net sales on line items reflect discounts and sales reversals. A later return can change what you earned from a redemption.

For a campaign review, keep the original order date and add a separate review date for returns. Use a consistent reporting currency across markets. If you combine stores, include the store identifier in your duplicate check because separate stores can issue the same order reference.

Take the reconciled basket to the [unit economics calculator](/tools/unit-economics) and account for product cost, fulfilment and paid acquisition. If the welcome offer leaves room for acquisition on its own but the combined basket loses money, review the combination settings before cutting the creator budget.

A redemption tells you the code was used. It can’t tell you whether the buyer would have ordered at full price. Keep that distinction in the campaign recap, especially if a public code circulated beyond its intended audience.

<section class="blog-cta">
  <h2>Check the basket before extending the offer</h2>
  <p>MlabsGrowth can review how your code interacts with automatic offers and check what shoppers see on the product page, in the cart and at checkout.</p>
  <p><a href="/services/store-conversion">Request a Shopify conversion review</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- Shopify Help Center, [Sales reports](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/sales-report), accessed 21 December 2026.
- Shopify Help Center, [Combining discounts](https://help.shopify.com/en/manual/discounts/discount-combinations), accessed 21 December 2026.
- Shopify Help Center, [Finance reports](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/finances-report), accessed 21 December 2026.
