---
title: Collections and search
nav_order: 7
---

# Collections and search

## Collection page
A collection page shows the collection's title, description and image, its filters and sorting, and its
products as a grid of cards. Each card shows the product image, title, price (*From $49* when
variants have different prices), the compare-at price struck through when the product is on sale,
the unit price, and *Sold out* when no variant can be bought. The price, compare-at price and unit
price all belong to one variant: the cheapest one in stock (or the cheapest, when none is), so a
card never shows one size's price with another size's sale or unit price. When a product's color option has
swatches set in the admin (see [Variant options and color swatches](product-pages.md#variant-options-and-color-swatches)), the card also
shows its colors under the price (up to five, then *+3* for the rest), with a ring around the one
in the photo. Choosing another color, with a click, a tap or the arrow keys, keeps the customer on
the page: the photo fades to that color's, the price and *Sold out* follow, and the card's link
opens the product page on that color. A color with sizes keeps the size already shown when it's
in stock in the new color, or takes its cheapest size in stock. A variant without its own image
shows the product's main image. A collection with no products says
so and links to the rest of your catalog; when filters leave no products, it offers **Clear all**.

| Setting | What it does |
| --- | --- |
| **Products per page** | From 6 to 36. Page links appear under the grid when there are more. |
| **Show collection image** | The collection's image beside the title on large screens, under it on phones. On by default. |

Write the collection's description and add its image in **Products > Collections**. The description
appears under the title, so keep it to a few lines. The image is cropped to a 3:2 landscape shape;
set its focal point in the admin to choose what stays in view.

## Filters and sorting
Filters appear in a sidebar on large screens, and behind a **Filters** button above the products
on phones and tablets. Chosen
filters show above the products as chips that remove them with one click. The products update
without reloading the page; without JavaScript, the filter form still works with its **Apply filters**
button.

Shopify supplies the filters, so you set them up in the **Search & Discovery** app, not in the
theme:

1. Install Shopify's free **Search & Discovery** app if your store doesn't have it.
2. In the app, open **Filters** and click **Add filter**. Choose a source: availability, price,
   product type, vendor, tags, a product option (such as Color or Switch type) or a metafield (such
   as one of your [spec metafields](product-pages.md#technical-specs)).
3. Save, and drag the filters into the order you want.

Filters apply as soon as a customer picks them, without reloading the page. A price range applies
when the customer presses Enter or moves on from the price fields, so it isn't applied halfway
through typing. While a price range is applied, each card shows the lowest price within it: a gift
card sold at $10, $25, $50 and $100 shows *From $50* when the range is $50 to $100.

A **Color** filter shows swatches when its source is the Color category metafield and you turn on
swatches for it in the app. See [Variant options and color swatches](product-pages.md#variant-options-and-color-swatches).

Shopify doesn't show filters on collections with more than 5,000 products.

The sort menu lists Shopify's sort options (featured, best selling, alphabetical, price and
date). Choose each collection's default order in **Products > Collections**, under **Sort**.

## Collections list page
The page at `/collections` shows every collection as a card, in its **Collections grid** section.

| Setting | What it does |
| --- | --- |
| **Collections per page** | From 3 to 48. |

To show only some collections, or in a chosen order, add a **Collection list** section to a page
or the home page instead. See [Collection list](sections.md#collection-list).

## Search page
The search page shows results for products, articles and pages, with buttons to show one type at a
time. Product results have the same filters and sorting as collections.

| Setting | What it does |
| --- | --- |
| **Results per page** | From 6 to 36. |

When nothing matches, the page suggests checking the spelling or trying a more general word.

## Search suggestions
The search icon in the header opens a search dialog. As customers type, it suggests search terms,
products (with image and price, or *Sold out*), collections, articles and pages. Customers can move
through the suggestions with the arrow keys; **Enter** opens the highlighted one, or the full
results when none is highlighted.

Suggestions come from Shopify's search. To improve them, add synonyms in the **Search & Discovery**
app (for example *mouse* and *mice*), and give products clear titles, product types and tags.
