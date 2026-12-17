---
title: Sections
nav_order: 5
---

# Sections for the home page and other pages

Sections are the building blocks of a page. In the theme editor, click **Add section** on any page
to add one, drag sections to reorder them, and click the eye icon to hide one without deleting it.
The home page starts with a **Hero**, a **Featured product** and **Featured products**.

The product page has its own sections, explained in [Product pages](product-pages.md).

## Hero
The first thing customers see: your main heading, a short text and a button, with an image beside
them or a video behind them.

| Setting | What it does |
| --- | --- |
| **Heading** | The big heading. |
| **Text** | A sentence or two under the heading. |
| **Button label** / **Button link** | The button under the text. Leave the label empty to hide it; without a link it goes to all products. |
| **Background video** | A short, muted loop shown behind the text. It replaces the image when both are set. |
| **Video focus** | **Left**, **Center** or **Right**: the part kept in view when the video is cropped, on phones and narrow windows. |
| **Image** | Shown beside the text on large screens, and under it on phones and tablets, cropped to 4:3. |

As the first section of your home page, the hero's heading is the page's main heading for search
engines and screen readers. Anywhere else (further down, or on a page that has its own title) it's
a section heading, which looks the same. If another section comes first on your home page, its
heading (or a featured product's title) is the main heading instead, so give that section a
heading. The hero can't go in the header or the footer.

### Background video
- Upload an MP4 of 5 to 15 seconds that loops without a visible jump. 1920 × 1080 is enough.
- On computers and tablets the video fills the hero behind the text, which sits on the left half,
  so keep your product on the right side of the frame. On phones the video sits above the text,
  cropped around **Video focus**.
- A shade in your background color keeps the text readable. It's strongest at the left edge and
  fades out before the middle, so the end of a long line sits on little shade: keep the left side
  of the video calm and close to your background color, and the heading short.
- The video has no sound and no player controls. A pause button lets visitors stop it.
- Visitors who turn off motion in their device settings, or who use a data saver, see a still
  image and can press play. The video isn't downloaded until it plays.
- Until the video starts, the preview image Shopify makes for your upload shows in its place, so
  the page doesn't wait for the video.

## Featured product
One product with its images, price and buy buttons, on any page. It works like the main area of
a product page: choose the **Product**, then add, remove and reorder its blocks (title, price,
SKU, description, buy buttons, stock status, collapsible rows, text, custom Liquid and app blocks). The
**Length** and **Width** settings draw dimension lines around the product image; see
[Dimension lines](product-pages.md#dimension-lines).

Until you choose a product, the section shows a sample product, on your live store too.

## Featured products
A grid of product cards. When there are no products to show, the theme editor shows sample cards
and your live store leaves the section out.

| Setting | What it does |
| --- | --- |
| **Heading** | The heading above the grid. |
| **Collection** | The products to show. Leave empty to show all products. |
| **Products to show** | From 2 to 12. |

## Collection list
Cards for the collections you choose.

| Setting | What it does |
| --- | --- |
| **Heading** | The heading above the cards. |
| **Collections** | Choose up to 12. Each card shows the collection's image, title and number of products; the image comes from the collection, or its first product. |
| **Columns on desktop** | From 2 to 4. Phones show one column and tablets two. |
| **Image shape** | **Square**, **Landscape (4:3)** or **Portrait (4:5)**. |

Cropped image shapes keep each image's focal point in view. To set the focal point, open the
image in **Content > Files** and click the part that must stay visible.

## Image with text
A picture beside a few lines about a product, a collection or your store.

| Setting | What it does |
| --- | --- |
| **Image** | The picture. |
| **Image shape** | **Original** keeps the image's own proportions; **Square**, **Landscape (4:3)** and **Portrait (4:5)** crop it. |
| **Image position** | **Left** or **Right** of the text. On phones and tablets the image is always above it. |
| **Heading** / **Text** | The words beside the image. |
| **Button label** / **Button link** | Leave the label empty to hide the button; without a link it goes to all products. |

Without an image, the section shows a placeholder illustration, on your live store too.

## Multicolumn
Columns, each with an optional image, a heading, text and a link. Use it to list benefits, compare
options or point to collections. Add as many columns as you need; they wrap into rows.

| Setting | What it does |
| --- | --- |
| **Heading** | The heading above the columns. |
| **Introduction** | Optional. Leave empty to show only the heading. |
| **Columns on desktop** | How many columns fit in a row, from 2 to 4. Phones show one and tablets two. |
| **Image shape** | The shape of every column's image. |

Each **Column** block has an **Image** (optional), a **Heading**, **Text**, and a **Link label** and
**Link** (leave the label empty to hide the link; without a link it goes to all products).

## Rich text
A heading, a few sentences and a button: an announcement, a story or what your store stands for.

| Setting | What it does |
| --- | --- |
| **Heading** / **Text** | The words. |
| **Alignment** | **Left** or **Center**. |
| **Button label** / **Button link** | Leave the label empty to hide the button; without a link it goes to all products. |
| **Button style** | **Filled with the accent** or **Outlined**. |

## Video
A video with a cover image and a play button. The player loads only when someone presses play, so
the page stays fast. A new Video section starts with a sample YouTube video from Shopify, to show
how it looks: replace the link with yours.

| Setting | What it does |
| --- | --- |
| **Heading** | The heading above the video. |
| **Video uploaded to Shopify** | A video from your files. Used first when both are set. |
| **Or a YouTube or Vimeo link** | Paste the link to the video page. |
| **Cover image** | Shown until the video plays. Uploaded videos use their own preview when this is empty; YouTube and Vimeo videos need one. |
| **Video description** | Describe what the video shows, for people who use screen readers. It names the play button. |

An uploaded video takes its description from its alt text, which you edit in **Content > Files**.
Uploaded videos play with sound and player controls.

## FAQ
Questions that open to show their answers, with the heading kept in view beside them on large
screens.

| Setting | What it does |
| --- | --- |
| **Heading** | The heading beside the questions. |
| **Introduction** | Optional. Leave empty to show only the heading. |

Each **Collapsible row** block is one question:

| Setting | What it does |
| --- | --- |
| **Heading** | The question. |
| **Content** | The answer. |
| **Page** | Optional. Shows a page's content after the row's text, so one page (for example, your shipping policy) can feed several rows. |
| **Open by default** | Starts the row open. |

For a full FAQ page, create a page in **Online Store > Pages**, make a page template for it in the
theme editor, and add one FAQ section per topic.

## Newsletter
A heading, a short text and an email field. Subscribers appear in **Customers** with email
marketing consent. The footer has its own signup; use this section for a larger one on the home
page. On a page with both, signing up in one shows the confirmation in both.

## Contact form
A form whose messages Shopify emails to your store. On the contact page it takes the
page's title and text; see [Contact page](blog-and-pages.md#contact-page). Added to any other page,
it shows its **Heading** setting.

## Downloads
Drivers, firmware and manuals for your products, with buttons to filter them by category. It's
meant to be the main section of a downloads page (see
[Downloads page](blog-and-pages.md#downloads-page)): as the page's first section, its heading is the
page's main heading.

| Setting | What it does |
| --- | --- |
| **Eyebrow** | Optional short line above the heading. |
| **Heading** | The page's heading. |
| **Introduction** | Optional text under the heading. |

Each **Download** block is one product:

| Setting | What it does |
| --- | --- |
| **Product** | The product it's for. Its image is shown beside the links. |
| **Heading** | Leave empty to use the product title. |
| **Category** | For example *Mice* or *Keyboards*. When there are two or more categories, buttons above the list filter by them. |
| **Version** | The driver or firmware version, for example *2.4.1*. |
| **Driver link** / **Manual link** | Where the files are. Leave one empty to hide its button. A download with neither shows only in the theme editor. |

To host the files on Shopify, upload them in **Content > Files** and copy each file's link into the
block.

## Custom Liquid
Paste code into **Liquid code**: code from an app's instructions or small customizations. Code
here is yours to maintain and isn't covered by [support](support.md).
