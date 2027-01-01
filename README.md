# shopify-geo-ai-fixes — *Open-source Liquid patches & checklists to make Shopify stores accurately readable by ChatGPT Shopping, Perplexity, Claude, and Google AI Mode.*

Use these files to check what search crawlers and AI shopping agents receive from your Shopify storefront, and to keep prices, availability, shipping, and return information consistent. Every fix can be applied manually. None requires a paid service, and none guarantees indexing or inclusion in AI answers.

## Common problems

| Problem | What happens | Fix |
| --- | --- | --- |
| Dawn hidden "Sold out" HTML | Dawn's default `snippets/price.liquid` outputs a `price__badge-sold-out` badge even when the product is in stock. CSS hides the badge from shoppers, but parsers reading raw HTML can still see "Sold out". | [`snippets/price-dawn-sold-out-fix.liquid`](snippets/price-dawn-sold-out-fix.liquid) |
| AI crawler `robots.txt` blocks | A robots rule can prevent search crawlers from fetching product or collection pages. Separately, a firewall can return 403 or a challenge even when `robots.txt` allows access. | [`templates/robots.txt.liquid`](templates/robots.txt.liquid) |
| Missing or incomplete `/llms.txt` | The store has no concise description for agents, or its custom file contains outdated collections and policies. Shopify now serves a default file, so check the existing URL first. | [`llms.txt.example`](llms.txt.example) |
| HTML vs. JSON-LD mismatches | The visible page and structured data disagree on price, currency, stock, shipping, or returns. Barcodes may also be missing or stored incorrectly. | [`snippets/product-json-ld-geo.liquid`](snippets/product-json-ld-geo.liquid) |

## Before you edit your theme

1. In Shopify Admin, go to **Online Store > Themes**. Duplicate your live theme and work on the duplicate.
2. Save a copy of your current `https://your-store.com/robots.txt` and `https://your-store.com/llms.txt`.
3. On the duplicate theme, choose **... > Edit code**.
4. Preview the duplicate and check several products before publishing it: an in-stock product, a sold-out product, a sale product, and a product with both available and unavailable variants.

Reapply or review these changes when you update or switch themes.

## 1. Render Dawn's Sold out badge only when unavailable

File: [`snippets/price-dawn-sold-out-fix.liquid`](snippets/price-dawn-sold-out-fix.liquid)

1. Open your theme's existing **`snippets/price.liquid`**. This file is a replacement block, not a separate snippet to render.
2. Find the `{%- if show_badges -%}` block near the bottom.
3. Confirm that your file already defines `available`, `compare_at_price`, and `price`, as Dawn does. Dawn sets these from the selected variant or the product depending on `use_variant`.
4. Save a copy of the original block, then replace the entire block with the contents of this patch.
5. Save and preview. An available product should contain no `Sold out` badge in this price block. An unavailable product should show one.

The patch also renders the sale badge only when the product is available and `compare_at_price` is greater than `price`.

Test variant switching in both directions: from an available variant to a sold-out variant, and back. Dawn versions that reload the price block through the Section Rendering API render the new badge automatically. Older or heavily customized themes may only toggle CSS classes in the browser; if switching stops showing the correct badge, update that theme's variant-switching code or restore the original block.

Other theme sections, such as product cards, may output their own availability text. Check those separately if "Sold out" still appears elsewhere in the raw HTML.

### Manual check

```bash
curl -sL https://your-store.com/products/your-handle | grep -i "price__badge-sold-out"
```

On an in-stock Dawn product, this command should return nothing after the patch if all rendered prices use the patched snippet.

Guide: [Fix Shopify Dawn Hidden "Sold Out" HTML for AI Search](https://geo.wedia.cc/shopify-dawn-hidden-sold-out-ai-fix).

## 2. Configure AI crawler access in robots.txt

File: [`templates/robots.txt.liquid`](templates/robots.txt.liquid)

| Crawler | Operator | Purpose |
| --- | --- | --- |
| `OAI-SearchBot` | OpenAI | Indexes pages for ChatGPT search |
| `GPTBot` | OpenAI | Crawls content that may be used to train OpenAI models |
| `ChatGPT-User` | OpenAI | Fetches pages in response to user actions; user-initiated requests may not follow robots.txt |
| `PerplexityBot` | Perplexity | Indexes pages for Perplexity search |
| `ClaudeBot` | Anthropic | Crawls content that may be used to train Anthropic models; Anthropic uses other crawlers for search and user requests |
| `Google-Extended` | Google | Controls certain Gemini training and grounding uses; it is not the crawler used by Google Search |

Google AI Mode and AI Overviews use Googlebot. Make sure Googlebot can access your public pages too.

### Install

1. Save your current `/robots.txt`. If its default rules already allow the crawlers you want, you may not need a custom template.
2. In the duplicate theme's code editor, open or create **`templates/robots.txt.liquid`**. If one already exists, merge your custom rules rather than deleting them.
3. Paste this repository's template, review the six crawler names, and save.
4. After publishing, fetch `https://your-store.com/robots.txt` and compare it with your saved copy.

The first loop preserves Shopify's default groups. The second loop creates one shared group for the six AI crawlers and repeats the rules from Shopify's default `User-agent: *` group. This keeps default restrictions, such as those for carts and checkout, in effect for those crawlers.

> **Note:** Under [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-2.2.1), a crawler that matches a specific user-agent group follows that group and does not also inherit the `User-agent: *` rules. Adding only `User-agent: OAI-SearchBot` and `Allow: /` would therefore drop the default restrictions for that crawler. If you merge custom default rules into the first loop, repeat them in the second loop as well.

### Exclude crawlers used for training

To opt out of training crawls while keeping search crawlers allowed, remove the relevant crawler from the shared AI group and append a separate group. For example, remove `User-agent: GPTBot` and add:

```text
User-agent: GPTBot
Disallow: /
```

You can do the same for `ClaudeBot` or `Google-Extended`. Simply deleting a crawler's line makes it fall back to the default `User-agent: *` rules.

If your customized file already contains another group for one of these crawlers, review and consolidate those rules.

### Check firewalls

`robots.txt` does not override firewall or bot-protection settings. If crawlers are still blocked, review your Cloudflare, WAF, or Shopify security-app logs using the crawler operators' published verification methods. A request with a copied user-agent string does not prove how the real crawler is treated.

Guide: [Shopify llms.txt & AI Crawler Setup Guide](https://geo.wedia.cc/shopify-llms-txt-ai-crawler-guide).

## 3. Check or customize /llms.txt

File: [`llms.txt.example`](llms.txt.example)

1. Open `https://your-store.com/llms.txt`. Shopify serves this file by default, mirroring `/agents.md`. If the existing content is accurate and sufficient, keep it.
2. If you need custom content, copy `llms.txt.example` and replace all placeholders and `your-store.com` URLs.
3. Delete the opening comment block so the file starts with the `#` heading.
4. In the duplicate theme's code editor, create **`templates/llms.txt.liquid`** and paste the cleaned content. Save and publish when ready.
5. Fetch `/llms.txt` again and confirm that it returns the intended text.

Shopify resolves `/llms.txt` in this order: `templates/llms.txt.liquid`, then `templates/agents.md.liquid`, then Shopify's default. If you customize the file, preserve any useful agent instructions from your existing `/llms.txt`, such as UCP or MCP endpoints. These templates have a restricted Liquid context; see [Shopify's llms.txt.liquid documentation](https://shopify.dev/docs/storefronts/themes/architecture/templates/llms-txt-liquid).

Alternative hosting options:

- **Cloudflare Worker or reverse proxy:** If your primary domain already routes through a supported proxy, serve the cleaned file at `/llms.txt` with HTTP 200 and `Content-Type: text/plain; charset=utf-8`.
- **Shopify URL redirect:** Upload the cleaned file in **Content > Files**, then create a redirect under **Content > Menus > URL redirects**. Use this only if `/llms.txt` returns 404; Shopify URL redirects work for broken URLs and do not replace an existing page.
- **Shopify app proxy:** An app can generate content at a path such as `/apps/llms`. It does not directly serve the root `/llms.txt`.

`/llms.txt` is optional. Keep your XML sitemap accurate and accessible regardless of whether you customize it.

## 4. Add consistent Product JSON-LD

File: [`snippets/product-json-ld-geo.liquid`](snippets/product-json-ld-geo.liquid)

The snippet reads the selected or first available variant and outputs one Schema.org `Product` with an `Offer`, product identifiers, shipping details, and a return policy. It does not output ratings or reviews.

### Install

1. In the duplicate theme, search for existing Product structured data: `structured_data`, `application/ld+json`, and `"@type": "Product"`. In Dawn, check **`sections/main-product.liquid`** for `{{ product | structured_data }}`.
2. Create **`snippets/product-json-ld-geo.liquid`** and paste the contents of this repository's file.
3. Edit the shipping and return values described below.
4. Replace the existing Product JSON-LD in your main product template or section with:

   ```liquid
   {% render 'product-json-ld-geo', product: product %}
   ```

   Do not add it globally to `layout/theme.liquid`, and do not leave two conflicting Product blocks on the same page. Check SEO apps for additional Product markup.
5. Save, preview a product page, and validate the result with the [Schema Markup Validator](https://validator.schema.org/) or [Google Rich Results Test](https://search.google.com/test/rich-results). For an unpublished theme, copy the rendered JSON-LD from the preview and paste it into the validator's code view.

### Configure shipping and returns

The included values are examples: free shipping to the US, 1–2 days of handling, 3–7 days of transit, and free mail returns within 30 days. Replace them with your published policy.

| Field | What to set |
| --- | --- |
| `shippingDestination.addressCountry` | Two-letter destination country code, for example `US`, `GB`, or `DE` |
| `shippingRate.value` and `.currency` | Your shipping charge and its currency; the value is not automatically converted between markets |
| `handlingTime` and `transitTime` | Minimum and maximum days |
| `applicableCountry` | Country covered by your return policy |
| `merchantReturnDays` | Number of days in your return window |
| `returnMethod` and `returnFees` | How customers return items and who pays |

For multiple destinations, change `shippingDetails` to a JSON array of `OfferShippingDetails` objects. If you do not accept returns, set `returnPolicyCategory` to `https://schema.org/MerchantReturnNotPermitted` and remove `merchantReturnDays`, `returnMethod`, and `returnFees`. Remove the shipping or return object entirely if you cannot describe that policy accurately, and make sure the remaining JSON has no trailing comma.

The snippet declares new products (`NewCondition`). Change `itemCondition` if you sell used or refurbished items.

### Check barcodes

Enter valid GS1 barcodes in each variant's **Barcode** field in Shopify Admin. The snippet maps values that are 12, 13, or 14 characters long to `gtin12`, `gtin13`, and `gtin14`. It checks length only, so review any internal barcodes of those lengths and make sure the values are numeric. Other identifiers are omitted from the GTIN fields; the SKU is still output when present.

### Limitations to review

- The snippet describes one variant. For products whose variants differ in price, identifiers, or availability, consider extending it to a `ProductGroup` with separate variants or multiple offers.
- Check localized domains and Shopify Markets. Offer URLs use `shop.url`, and shipping values are static.
- If a currency switcher or discount app changes the visible price after page load, verify that the displayed price and currency still match the JSON-LD.
- Division by 100 follows Shopify's usual Liquid money representation. Confirm rendered prices if your store uses a currency with a different minor-unit convention.

Guide: [Shopify ChatGPT Shopping JSON-LD Audit & Schema Guide](https://geo.wedia.cc/shopify-chatgpt-shopping-json-ld-audit).

## Verification checklist

- [ ] `/robots.txt` contains Shopify's default rules and the intended AI crawler rules.
- [ ] Public product and collection pages return HTTP 200 without a password page or challenge.
- [ ] `/sitemap.xml` lists your products and collections.
- [ ] `/llms.txt` returns accurate text, whether default or customized.
- [ ] In-stock product pages do not render unused Dawn Sold out badges.
- [ ] Switching between available and sold-out variants shows the correct badge.
- [ ] Each product page has one consistent set of Product structured data.
- [ ] JSON-LD price, currency, and availability match the visible page.
- [ ] SKUs and GTINs match the actual variants.
- [ ] Shipping and return data match the policies published on the store.

## Automated check with ShopGEO

[ShopGEO](https://geo.wedia.cc/) offers a free deterministic check for one public Shopify product page. Enter the URL in your browser, and ShopGEO fetches the page and related store files over HTTP to check crawler access, discovery files, and structured data. No login or Shopify OAuth connection is required. Run it before and after publishing theme changes, and use the manual checks above to confirm anything it flags.

This repository is maintained by the team behind ShopGEO.

## License

[MIT](LICENSE). Not affiliated with or endorsed by Shopify Inc.
