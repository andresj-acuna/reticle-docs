---
title: FAQ
nav_order: 11
---

# FAQ

## Product pages

### The technical specs don't show on my product page
The **Technical specs** section hides rows without a value, and hides itself when no row has one.
Check that:
- each **Spec row** is connected to a metafield (in the theme editor, the row shows a note when it
  isn't);
- the product has values in those metafields, in its page in your admin;
- the product uses the template you edited (its **Theme template** in your admin).

See [Set up your specs](product-pages.md#set-up-your-specs).

### My colors show as plain buttons, not swatches
Swatches need the **Color** option to be connected to the color metafield of the product's
category. See [Variant options and color swatches](product-pages.md#variant-options-and-color-swatches).

### There's no "View in your space" button
It appears only for 3D models, and only on phones and tablets that support augmented reality. On a
computer, customers can still turn and zoom the model with **View in 3D**.

### My 3D model is the wrong size in augmented reality
Augmented reality uses the model's own units, read as meters. Export the model at its real size in
meters (a 125 mm mouse is 0.125 units long) and upload it again.

### The stock status block doesn't show "Only 3 left"
First, add the **Stock status** block to the product section: it isn't in the template at first.
It appears only when the variant's inventory is tracked, its quantity is at or below **Low stock
threshold**, and the variant stops selling at zero (**Continue selling when out of stock** is off).

### Pickup availability doesn't show
Turn on local pickup for at least one location in **Settings > Shipping and delivery > Local
pickup**, and stock the variant at that location. A variant that's sold out at every location
shows no pickup details.

## Store-wide

### Links and the focus outline aren't exactly my accent color
When your accent is hard to read as text on your background, the theme uses a lighter or darker
version of it for text, links and focus outlines, so they stay readable. Buttons and fills keep
your exact color. See [Contrast notices](theme-settings.md#contrast-notices).

### Can I use light colors?
Yes. Set **Background** to a light color and **Text** to a dark one; every other shade is mixed
from them. Choose an accent dark enough to read on the light background.

### The hero video doesn't play on my phone
It stays still when the phone asks for reduced motion (an accessibility setting) or is saving
data. Some phones also block videos from playing on their own in low power mode. Visitors can
press play to start it.

### Filters don't appear on my collection
Add filters in the Search & Discovery app; the theme shows the ones you set up there. Shopify
doesn't show filters on collections with more than 5,000 products. See [Filters and sorting](collections-and-search.md#filters-and-sorting).

### Shop Pay Installments or Follow on Shop don't appear
Both need Shop Pay, which needs Shopify Payments. Shop Pay Installments also depends on your
country and the product's price; Shopify decides when to show it.

### How do I change words like "Add to cart"?
In **Online Store > Themes**, open the theme's menu (**…**) and choose **Edit default theme
content**. Search for the words and type your own.

### How do I translate the theme?
The theme's text is in English. Add a language in **Settings > Languages**, then translate the
theme and your content with Shopify's Translate & Adapt app. Words you don't translate show in
English.

## Known limitations
- Products with more than 250 variants: customers can choose only among the first 250. See
  [Variant options and color swatches](product-pages.md#variant-options-and-color-swatches).
- The quantity field doesn't show B2B quantity rules. See [Buy buttons](product-pages.md#buy-buttons).
- For a moment after a quantity change, prices in the cart drawer can be written in a different
  format. See [Cart drawer](cart.md#cart-drawer).
- On a page with two newsletter signups, signing up in one shows the confirmation in both. See
  [Newsletter](sections.md#newsletter).
- Some accent and background pairs stay below 4.5:1 even after the theme adjusts the accent. See
  [Contrast notices](theme-settings.md#contrast-notices).
- The shade behind the hero text fades out before the middle of the screen. See
  [Background video](sections.md#background-video).

## Updates

### How do I update the theme?
When a new version is out, **Online Store > Themes** shows an update notice on the theme. Updating
adds the new version to your theme library with your settings, sections and content, so you can
check it before publishing. Changes you made to the theme's code aren't carried over: make them
again in the new version, or keep a list of them.

### Where do I see my theme's version?
In **Online Store > Themes**, under the theme's name.
