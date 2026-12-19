---
title: Accessibility and performance
nav_order: 10
---

# Accessibility and performance

## What the theme does for you
- **Keyboard.** Every menu, dialog, drawer, filter and button works with the keyboard. The focused
  element always has a visible outline in your accent color, adjusted when needed so it stands
  out from the background. A *Skip to content* link is the first stop on every page with the header. **Escape**
  closes menus, dialogs and the cart drawer, and focus returns to the button that opened them.
- **Screen readers.** Buttons and fields have names, and changes that happen without reloading
  the page are announced: an item added to the cart, the number of results after filtering, the
  price and availability of the chosen variant, and its unit price when it changes (for products
  sold by weight or volume). On sale, the sale price and the regular price are both named.
- **Contrast.** Text meets the WCAG 2.2 AA contrast level on the default colors, and the theme
  editor warns you when your colors fall below it. See [Contrast notices](theme-settings.md#contrast-notices).
- **Touch targets.** Buttons, menu items and form controls are at least 44 px tall, and every
  target meets WCAG's 24 × 24 px minimum.
- **Motion.** Animations are short and only play for visitors who haven't asked their device for
  reduced motion. Nothing advances on its own: there are no rotating slideshows. The hero's
  background video is the only thing that plays by itself; it has a pause button and stays still
  for visitors who ask for reduced motion.
- **Speed.** Images come in the size each screen needs, and those below the first screen load as
  the visitor scrolls. The page's main image loads first. Product videos, the Video section, YouTube and
  Vimeo players and 3D models load only when the visitor presses play. The theme uses no external scripts beyond
  Shopify's own.

## What to check when you add content
- **Alt text.** Describe each product image in its alt text (for example *Pulse X wireless mouse
  in black, seen from above*). Leave alt text empty only for images that are pure decoration. Add
  alt text to collection images and article images too.
- **Videos.** Fill in **Video description** in the Video section, and write alt text for uploaded
  videos in **Content > Files**. If a video has speech, upload it with captions or link to a
  YouTube video with captions.
- **Text in images.** Don't put important words inside images: screen readers can't read them,
  and they don't resize. Use the sections' heading and text settings instead.
- **Links and buttons.** Write labels that say where they lead (*Shop mice*, *Read the warranty*),
  not *Click here*.
- **Headings.** In rich text (descriptions, pages, articles), use headings in order: Heading 2 for
  main parts, Heading 3 inside them.
- **Hero video.** Keep it to 5–15 seconds and 1080p; a longer or larger file slows the first
  visit on phones.
- **Apps.** Each app can add its own scripts to every page. Check your store's speed in Shopify's
  web performance report after installing one, and remove apps you don't use.
