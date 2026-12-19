---
title: Header and footer
nav_order: 4
---

# Header and footer

The header and footer appear on every page. In the theme editor, select **Header** at the top of
the sidebar or **Footer** at the bottom.

You can add a **Custom Liquid** section to either of them, and a **Newsletter** section above the
footer. The other sections go in the page itself, between the header and the footer.

## Header
| Setting | What it does |
| --- | --- |
| **Menu** | The menu shown in the header. Defaults to your `main-menu`. |
| **Customer account menu** | Links shown in the account menu. Use the same menu as your customer account pages. |
| **Show country/region selector** | Appears when the store sells to more than one country or region. Add them in **Settings > Markets**. |
| **Show language selector** | Appears when the store has more than one published language. Add them in **Settings > Languages**. |

### Menus
Build menus in **Content > Menus**. The header shows up to three levels:

- **Top-level items** sit in the header bar.
- **Items nested under a top-level item** open in a dropdown when customers point at or click the
  top-level item. If that item links to a page (for example a collection), the dropdown starts with
  an *All …* link to it, such as *All Mice*. To make a top-level item that only opens its dropdown,
  enter `#` as its link.
- **Items nested one level deeper** are listed under their parent inside the dropdown, for
  example individual products under a collection.

On phones and tablets, and on larger screens when the links don't fit in one row, the menu opens
from a **Menu** button. On phones it's a full-height panel, and the country and language selectors
move into it.

The header marks the item for the page the customer is on, including its parent, so customers can
see where they are.

### Store name
Without a logo (**Theme settings > Logo**), the header shows your store name. On phones and
tablets, when the name doesn't fit beside the search, account and cart icons, the icons move to a
second row under it, so the name keeps its size and its words stay whole. A single word too long
for the screen breaks onto the next line.

### Search, account and cart
- **Search** opens a search dialog with suggestions for products, collections, articles and pages
  as customers type. See [Collections and search](collections-and-search.md).
- **Account** appears when customer accounts are turned on in **Settings > Customer accounts**.
  It opens Shopify's account menu, with sign-in and the links from **Customer account menu**.
- **Cart** shows the number of items and opens the [cart drawer](cart.md).

## Footer
| Setting | What it does |
| --- | --- |
| **Menu** | The links shown in the footer. Defaults to your `footer` menu. |
| **Show newsletter signup** | An email field that adds subscribers to your customers, with email marketing consent. |
| **Newsletter heading** | The heading above the email field. |
| **Show social media icons** | Icons for the profiles you added in **Theme settings > Social media**. |
| **Show Follow on Shop** | Lets customers follow your store in the Shop app. Needs Shop Pay to be turned on. |
| **Show country/region selector** | Appears when the store sells to more than one country or region. |
| **Show language selector** | Appears when the store has more than one published language. |
| **Show payment icons** | Icons of the payment methods your store accepts, as set in **Settings > Payments**. |

The footer shows only the top-level items of its menu; it has no dropdowns. A good footer menu
holds your support and policy pages: shipping, returns, warranty, FAQ, contact, search.

The copyright line with your store name and the current year is added for you.

### Newsletter subscribers
Subscribers appear in **Customers**, marked as subscribed to email marketing. Send them emails with
Shopify's own email marketing tools or any email app that reads Shopify's customer list.
