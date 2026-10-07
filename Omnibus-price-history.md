Omnibus price history records every price change of your WooCommerce products and variations. Next to each reduced price it shows the lowest price from the 30 days before the reduction, as the EU Omnibus Directive requires of shops that announce price reductions (Article 6a of Directive 98/6/EC, added by Directive (EU) 2019/2161).

The module is on by default on every site with WooCommerce. It starts recording when it first runs, so it knows only the prices from that moment on.

| | |
|---|---|
| Module ID | `omnibus` |
| Default | On |
| Available | When WooCommerce is active. Otherwise SafeHouse shows "Needs WooCommerce." |
| WP-CLI | `wp shouse omnibus` (only while the module runs) |
| Since | 0.2.0 |

## How it works

### What is recorded

WooCommerce keeps the price a product sells for in the `_price` field. SafeHouse adds a row to its price history every time that field changes through WordPress, whoever changes it: the product editor, the REST API, an import or a scheduled sale. Nothing is written while pages are shown.

A row is added only when:

- the product is a simple product (or another type with one price of its own) or a variation;
- the price is a number above 0;
- it differs from the last recorded price of that product.

Before a price is overwritten, SafeHouse also records the outgoing price if the history does not already end with it. That happens at the first change after recording started, or after a change SafeHouse did not see. The outgoing price is dated as early as it is known to apply: the start of recording, or one second after the previous row if that is later. This can only lower the figure shown, never raise it. Some importers delete the price and add it again; the outgoing price is recorded in that case too.

Not recorded:

- the parents of variable, grouped and variable subscription products, whose prices WooCommerce derives from their variations or children;
- a product that has more than one `_price` value;
- a price of 0 or an empty price;
- prices changed in the database with SQL;
- prices that another plugin changes only for display, for example per user role.

### How the lowest price is found

For a reduced product, SafeHouse looks at the 30 days before the current price took effect. The lowest price in that period counts, and so does the price that was in effect when the period began. The period is exactly 30 times 24 hours.

For example, a product has this history:

| From | Price |
|---|---|
| 1 July | 80 |
| 1 August | 100 |
| 11 September | 70 (a short sale) |
| 16 September | 100 |
| 1 October | 90 (the current reduction) |

On 1 October the period runs from 1 September to 1 October:

- 100 from 16 September falls in the period and counts.
- 70 from 11 to 16 September falls in the period and counts.
- 100 from 1 August was the price in effect on 1 September, so it counts.
- 80 ended on 1 August, before the period began, so it does not count.

The product shows:

```text
Lowest price in the 30 days before the reduction: 70
```

Two more cases:

- **A further reduction looks back from itself.** If the same product drops from 90 to 80 on 20 October, the period runs from 20 September. The price in effect then was 100, and 90 followed, so the line shows 90. The sale at 70 ended before the period and no longer counts.
- **A raise before a sale does not help.** A product sells for 100 for months, is raised to 120 on 1 October and reduced to 90 on 10 October. The period runs from 10 September, when the price was 100, so the line shows 100, not 120.

If the current price is not the last one on record (it changed in a way SafeHouse did not see), SafeHouse measures the 30 days back from the moment the page is shown.

### Nothing earlier on record

When the history holds nothing from before the current price, SafeHouse shows the product's regular price as the lowest price. This happens to:

- a product that was already reduced when recording started;
- a product created with a sale price already set, whose first recorded price is the sale price.

The regular price stays until the product's price next changes. From then on, the earlier price is on record and the figure comes from the history. A product with nothing on record and no regular price above 0 shows no line.

`wp shouse omnibus status` shows where each figure comes from: `history` or `regular`.

### Where the line appears

SafeHouse adds the line wherever WooCommerce prints a product price through `get_price_html()`, which covers:

- product pages, in classic and block themes;
- product lists, such as the shop page and category pages;
- the variation a customer picks on a variable product.

The line appears only next to a price that WooCommerce reports as on sale. A sale scheduled for later shows nothing until it starts. Prices in wp-admin get no line.

For a **variable product**, WooCommerce crosses out the price on the product itself only when all variations cost the same. Then one line appears there, with the lowest figure among the visible reduced variations. When the variations cost different amounts, the price range gets no line, and each reduced variation shows its own line when the customer picks it.

![A reduced product in a block theme: the crossed-out regular price, the sale price, and the line "Lowest price in the 30 days before the reduction: $129.00"](images/omnibus-product.png)

A **grouped product** gets no line of its own. Each of its products shows its own line where its price appears, for example in the grouped product's list.

The line follows the price, as HTML:

```html
<small class="shouse-omnibus" style="display:block">Lowest price in the 30 days before the reduction: PRICE</small>
```

PRICE is formatted by WooCommerce and follows the shop's setting for showing prices with or without tax. Use the `shouse-omnibus` class to style the line in your theme.

## Settings

On **SafeHouse** → **Modules** → **Omnibus price history**, select **Details**.

| Setting | Default | What it does |
|---|---|---|
| **Show the lowest price next to reduced prices** | On | "Shops that show reduced prices must show this. Prices are still recorded while it is off, so the figures are right when it comes back on." |
| **Wording** | Empty | "Leave empty for the standard wording. Write %s where the price goes; without it, the price goes at the end." Up to 200 characters. |

While the module runs, **Details** also shows "Recording since DATE. Price changes on record: CHANGES, for PRODUCTS products and variations."

## Change the wording

The standard wording is "Lowest price in the 30 days before the reduction: %s". It is translated with the rest of SafeHouse; on a Polish site, for example, it reads "Najniższa cena z 30 dni przed obniżką: %s".

1. Go to **SafeHouse** → **Modules** → **Omnibus price history** and select **Details**.
2. In **Wording**, enter your text with `%s` where the price goes, for example:

   ```text
   Lowest price in the previous 30 days: %s
   ```

3. Select **Save Changes**.

Only the first `%s` is replaced. Without `%s`, the price goes at the end, after a space. HTML tags are removed when you save.

Your wording is one string for every language. On a multilingual site, leave **Wording** empty so each language gets its translation. SafeHouse has no filter for changing the text or the markup in code.

## Check the figures with WP-CLI

List every reduced product and the figure it shows:

```sh
wp shouse omnibus status
```

The first line reads `Recording since YYYY-MM-DD HH:MM UTC.` A table follows:

| Column | Holds |
|---|---|
| `id` | Product or variation ID |
| `name` | Product name |
| `price` | Current price |
| `regular` | Regular price |
| `lowest` | The lowest price shown |
| `source` | `history` (from recorded prices), `regular` (nothing earlier on record) or `none` (no line) |

Parents of variable, grouped and variable subscription products are skipped, because their figures belong to their variations or children. Add `--format=json`, `csv` or `yaml` for other output.

Show the recorded prices of one product or variation:

```sh
wp shouse omnibus history 123
```

The table has the columns `recorded` (date and time in UTC) and `price`, oldest first. In table format, one line follows:

- `Lowest price before the current one: 70 (history).`
- `Lowest price before the current one: 100 (regular); not shown, the product is not reduced.` when the product is not on sale;
- `No lowest price: nothing on record and no regular price.`

For a variable product, use a variation's ID: the parent has no history of its own. An unknown ID gives `Error: No such product.`

## With other Omnibus plugins

SafeHouse looks for other plugins that show the lowest price, by the folder of every active plugin:

| Plugin folder | Name SafeHouse shows |
|---|---|
| `omnibus` | Omnibus — show the lowest price |
| `wc-price-history` | WC Price History |
| `omnibus-by-ilabs` | Omnibus by iLabs |
| `omnibus-for-woocommerce` | Omnibus for WooCommerce |
| `product-price-history` | Product Price History for WooCommerce |

While one of them is active, **Show the lowest price next to reduced prices** is locked and reads, for example, "Handled by WC Price History, skipped here." SafeHouse then shows no line, so customers do not see two. It keeps recording prices, so its figures are ready if you remove the other plugin. Set `SHOUSE_IGNORE_OVERLAPS` to `true` to show SafeHouse's line anyway.

## What it stores

- Table `{prefix}shouse_price_history`: one row per price change, with the product or variation ID, the price (six decimals) and the time in UTC.
- Option `shouse_omnibus_since` (not autoloaded): when recording started. It is reset to the current time whenever the module is switched from off to on through the settings page or `wp shouse module enable omnibus`. Switching it on with `SHOUSE_MODULES` does not reset it.
- Option `shouse_omnibus_db_version`: the table version.

Retention:

- Once a day, rows older than one year are deleted, except each product's newest row from before that cutoff, which is still the price in effect after it.
- Permanently deleting a product or variation deletes its rows. Moving it to the trash does not.
- SafeHouse reads only the last 1000 rows of a product.

Uninstalling SafeHouse drops the table.

## Limitations

- SafeHouse knows only prices from the moment it started recording. A product already reduced at that point, or created with a sale price, shows its regular price until its price next changes.
- While the module is off, nothing is recorded. Switching it back on resets the recording start; rows from before are kept.
- Prices changed with SQL, and prices that other plugins change only for display, are not seen.
- A price of 0 is never recorded, so a period when a product was free does not count.
- The custom wording is one string for every language, and there is no filter for the text.
- The line appears only where the theme prints prices through WooCommerce's `get_price_html()`.
- SafeHouse applies one reading of the rule: the lowest price in the 30 days before the current price took effect, including the price in effect when that period began. Check that it matches how your country applies the Directive.

## Related pages

- [Modules](Modules)
- [Replacing other plugins](Replacing-other-plugins)
- [LiteSpeed page cache](LiteSpeed-page-cache)
- [Data and privacy](Data-and-privacy)
- [Command line reference](Command-line-reference#wp-shouse-omnibus)
