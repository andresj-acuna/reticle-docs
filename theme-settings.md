---
title: Theme settings
nav_order: 3
---

# Theme settings

Theme settings apply to the whole store. In the theme editor, open them with the gear icon
(**Theme settings**) in the left sidebar.

## Logo
| Setting | What it does |
| --- | --- |
| **Logo image** | Shown in the header, on the password page and on the gift card page. Without a logo, the store name is shown. Any shape works: wide, square or tall. |
| **Logo width** | The largest width, from 50 to 300 px, for the mobile logo too. An image narrower than that shows at its own width, not enlarged. Tall or square logos are limited by the header height instead. |
| **Mobile logo** | Optional. Shown in the header on screens narrower than 750 px instead of the logo, such as your symbol without the name. Square or wide images work best. |

Upload logos as PNG or SVG with a transparent background, so they sit on any background color.

## Favicon
**Favicon image** is the small icon browsers show in the tab. Use a square image of at least
32 × 32 px; a simple symbol reads better than a full logo at that size.

## Typography
| Setting | What it does |
| --- | --- |
| **Body** | The font for text, buttons, forms and the prices in product cards. |
| **Headings** | The font for page titles, section headings, product titles, the price on the product page, cart totals, the gift card balance, FAQ questions, spec group titles, filter names, the top items of the phone menu, and your store name when there's no logo. |

Both use Shopify's font library, so the fonts load from Shopify and need no license of your own.
Each one also loads its bold, italic and bold italic styles when the family has them, so bold or
italic words in body text and headings use the real styles instead of a browser imitation. Some
families have no italics (Unbounded, the default heading font, is one): there, italic headings lean
the upright letters.
Numbers in prices and specs line up in columns in most fonts.

While the fonts load, text shows in a font already on the device. With the defaults, Schibsted
Grotesk for body text and Unbounded Bold for headings, that font is sized to the real one's widths
and line heights, so most lines stay where they are when the real font arrives; a nearly full line
can still wrap differently. Other fonts get the device's plain font while they load.

## Layout
| Setting | What it does |
| --- | --- |
| **Page width** | **Narrow** keeps content within 1440 px; **Wide** lets it grow to 1760 px on large screens. |
| **Page margin** | The space between the content and the edges of the window, from 10 to 100 px. |

## Colors
Reticle uses four colors. Every other shade (card backgrounds, panels, dividers, secondary
text) is mixed from **Background** and **Text**, so a light palette works as well as a dark one.

| Setting | What it does |
| --- | --- |
| **Background** | The page background. |
| **Text** | Body text and headings. |
| **Accent color** | Buttons, links, the focus outline, selected options and highlights. |
| **Text on accent** | Text and icons on buttons filled with the accent. |
| **Corner radius** | Rounds text fields, buttons, option buttons and the focus outline, from 0 to 10 px. |

### Contrast notices
While you edit, the theme checks your colors against the WCAG contrast levels that keep text
readable, and shows a notice at the top of the preview (never on your live store):

- *Your accent color is hard to read as text on this background, so the theme uses an adjusted
  version for text, links and focus outlines.* Buttons and other fills keep your exact accent; only
  text-sized uses are lightened or darkened. If you'd rather keep your exact color everywhere,
  choose a brighter accent on a dark background, or a darker one on a light background. The
  adjustment has a limit: a very pale accent on a light background, a very dark one on a dark
  background, or any accent on a mid-gray background can stay below 4.5:1. If links still look
  hard to read, change the accent or the background the same way.
- *Secondary text is below 4.5:1 on this background.* Choose a text color with more contrast with
  the background.
- *Text on the accent is below 4.5:1.* Choose a darker or lighter **Text on accent**.

Accents that work well on the default black background: green #39FF6A, cyan #00E1FF, amber
#FFB020, violet #A57BFF (the default), magenta #FF3DCB and red #FF4D4D.

## Color swatches
| Setting | What it does |
| --- | --- |
| **Show on product pages** | A dot with each color or pattern beside the value's name in the buy buttons. Off, the values show their names only. |
| **Show on product cards** | The colors under the price on product cards (up to five, then *+3* for the rest), which customers can choose: the card's photo, price and link follow the chosen color. Off, cards show no colors. |

Swatches come from a Color option connected to a category metafield; see
[Variant options and color swatches](product-pages.md#variant-options-and-color-swatches). Turning
them off here keeps that connection, so filters and other themes can still use it. Filters show
swatches when the filter's display is set to swatches in the Search & Discovery app.

## Social media
Add the full address of each profile: **Instagram**, **TikTok**, **YouTube**, **Twitch**,
**Discord**, **X** and **Facebook**. Each one you fill in shows as an icon in the footer (turn the
icons on or off in the footer's **Show social media icons** setting). Leave a field empty to hide
that icon.

## Style preset
The theme has one style, **Reticle**. To go back to it after experimenting, use these values:

| Setting | Value |
| --- | --- |
| **Body** | Schibsted Grotesk Regular |
| **Headings** | Unbounded Bold |
| **Page width** | Narrow |
| **Page margin** | 24 px |
| **Background** | #0F0F0F |
| **Text** | #FFFFFF |
| **Accent color** | #A57BFF |
| **Text on accent** | #000000 |
| **Corner radius** | 4 px |
| **Logo width** | 140 px |
