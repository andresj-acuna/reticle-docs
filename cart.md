---
title: Cart
nav_order: 8
---

# Cart

Reticle has a cart drawer, which opens over the page, and a cart page at `/cart`.

## Cart drawer
The drawer opens when a customer adds a product to the cart or clicks the cart icon in the header.
On the cart page itself there's no drawer: the cart icon reloads the page, so the page and its
form always show the cart as it is.
After **Add to cart** it opens right away and its items appear as soon as the cart is updated. If
the product can't be added (for example, there's no more stock), the drawer closes and the reason
shows under the button. If only part of the quantity could be added, the message says so and the
cart icon's count includes what was added.
It lists each item with its image, options (for example *Color: Black*), subscription plan, gift
card recipient and unit price, with buttons to change the quantity or remove it. Under the items
are the discounts, the subtotal, a note about taxes and shipping, the **Checkout** button and a
**View cart** link to the cart page, where customers add an order note or pay with an express
checkout button.

Changes save right away, without reloading the page. A quantity can't go over what you have in
stock: the drawer sets it to what's available and shows Shopify's message, for example *Only 3
items were added to your cart due to availability.* **Checkout** waits for a change that's still
saving, so the order has it. If the cart was changed in another window in
the meantime, the drawer doesn't apply the change: it shows the cart as it is now and asks the
customer to try again. The drawer has no settings.

When a quantity changes, the drawer works out the new line price and subtotal at once, written in
the browser's standard format for your currency; a moment later your store's own figures replace
them. If your store writes prices another way (for example, with the currency symbol after the
amount), the format changes for that moment.

## Cart page
The cart page shows the same items in more room, plus the order note and the express checkout
buttons (Shop Pay, Apple Pay and others, depending on your payment settings). Customers change
quantities or the note and press **Update cart**; **Checkout** saves them too.

The page saves any quantity, even more than you have in stock. When it does, the item says so,
for example *Only 2 available.*, and a note under the title says checkout will lower it to what's
available. The item's quantity counts every line of it in the cart (the same product with
different details, such as an engraving, is a line of its own). There's no warning for products
that don't track inventory or that keep selling when out of stock (**Continue selling when out of
stock** on the product's variants).

| Setting | What it does |
| --- | --- |
| **Show order note** | A text field for instructions, such as a gift message or a delivery note. You see the note on the order in your admin. |

## Discounts
Automatic discounts, and discount codes applied through a discount link, show in the cart:

- **Discounts on an item** (for example 15% off mousepads) show on that item: the original price
  struck through, the new price, and the discount's name with the amount saved.
- **Discounts on the order** (for example $10 off orders over $150) show by name with the totals, above the
  total.

Customers enter discount codes at checkout. Create discounts in **Discounts** in your admin.

## Taxes and shipping note
Under the subtotal the cart says *Taxes and shipping are calculated at checkout.*, or *Taxes
included. Shipping is calculated at checkout.* when your prices include tax. Change whether prices
include tax in **Settings > Taxes and duties**.
