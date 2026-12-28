---
name: build-a-link
description: Create or change a Checkout Links link. Use when the user wants a link to a product or a ready-made cart, wants to change what a link sells, its address, tracking, limits, the page shown before checkout, or what a buyer gets for ordering through it.
---

# Build or change a link

A link puts a set cart in the store's checkout. It is identified by its `shortcode`; its address is what the seller shares.

## Creating

1. **Find the products.** `search_products` with the product's name or SKU. A link needs variant ids, not product names. If a product has several variants and the user did not say which, ask.
2. **Check what the search said.**
   - `requires_purchase_option`: the product can only be sold with one of its purchase options (a pre-order, a deposit, a subscription). Pass that option's id as the item's `purchase_option_id`.
   - Out of stock: say so before making the link.
   - Not sure a link can sell it (an id the user gave, a product just added to the store): `check_products` says for each variant whether a link can sell it and, if not, why: not on the Checkout Links sales channel (`publish_products` puts it there), a draft, archived, out of stock, or no such variant.
3. **`create_link`** with a `name` (the seller's own label) and `items`. Add a `path` when the user wants a readable address, like `vip-presale`; without one the link gets a short code. A taken path gets a number added, so read the address that comes back rather than assuming it.
4. **Give the user the link's address.** If the answer has `warnings`, tell the user what they say: a warning means the link was saved but something will not work as asked.

Create one link and show it before making more. A link that is wrong is cheaper to fix once than twenty times.

## Changing

`update_link` changes only what is sent. The rules that matter:

- `items` replaces the whole list. To add a product, send the current items and the new one.
- Inside `cart`, `tracking`, `access` and `preview`, a value left out stays as it is, and `null` removes it.
- The `tiers` of `promotions` and the `blocks` of `popup` are whole lists. Read the link with `get_link` first, then send the list back with the change made. A tier, reward or block sent with its `id` keeps the values it is not given; one without an `id` is new; one left out is removed.
- `order_tags` in `tracking` replaces the list of tags.
- A link's shortcode never changes. Its address changes only with `change_link_path`, and the old address then stops working at once: nothing redirects it. Before calling it, tell the user that anything already shared with the old address will break, and ask. The QR code keeps working.

Switch a link off with `active: false` rather than deleting it when the user may want it back. `delete_links` cannot be undone and the address stops working at once: confirm with the user first, naming the links.

## Copying a link, and templates

`duplicate_link` makes a new link with everything the original sets and its own address; the numbers start at zero and child links are not copied. Use it for "the same as last time, but…": copy, then change the copy with `update_link`. The copy is switched on at once, so when the original was off on purpose, say so or switch the copy off.

A template is a link kept only to copy from: it has no address and buyers cannot open it.

- `find_links` with `templates: true` lists the store's templates. `get_link` reads one.
- To make a link from a template, `duplicate_link` on the template.
- To keep a link as a template, `duplicate_link` with `as_template: true`. To make a template from nothing, `create_link` with `as_template: true`.
- When the user asks for a link "like our usual one", look at the templates before building from nothing.

## What to set, by what the user asks for

| The user wants | Set |
|---|---|
| To see where sales came from | `tracking`: `utm_source`, `utm_medium`, `utm_campaign`, `ref`, and `order_tags` for a tag on every order |
| A start or end time | `starts_at` and `ends_at` in `access`. A time without an offset, like `2026-11-27T09:00`, is the store's own time |
| A link that works once, or N times | `usage_limit` in `access` |
| One order per customer | `once_per_customer` in `access` |
| A code to open it | `passcode` in `access`: exactly four digits |
| A minimum or maximum in the cart | `cart`, or `min_quantity` and `max_quantity` on an item |
| Money off one product | the item's `discount`: `{percentage: 20}` or `{amount: 5}` in the store's currency |
| Money off the order, free shipping, a free gift, an existing code | `promotions` (below) |
| A page before checkout | `popup` (below) |
| Something written on an order's line | the item's `attributes`: `{"Engraving": "Anna"}`. The item's whole set: one left out is removed |
| A link for a company buyer | `b2b: true` in `access`. The store needs B2B, and the link cannot have a popup |
| A reorder link, or one customer's own link | see the personal-links skill |
| The page restyled | `page_css` (below) |
| A QR code for print or a screen | `get_link_qr` (below) |
| The link shown on the seller's public page | `on_page: true`. Off unless put there |
| A nicer preview when shared | `title`, `description` and `image` in `preview` (the image is the full address of a picture, with https) |

## Promotions

Promotions are tiers. Each tier has a condition and its rewards.

- `condition`: `always`, or `cart_total` (in the store's currency) or `cart_quantity`, with `min` and optionally `max`.
- A tier can have a second condition, `and`, of the other kind: "from 50 in the cart and at least 3 items". Both must hold. `and: null` removes it.
- Reward `type`: `order_discount` (`percentage` or `amount`), `free_shipping`, `free_gift` (`variant_id`), `discount_code` (`code`, an existing code of the store).
- A free gift is one unit per reward. For two of a gift, add the reward twice.
- A gift can be the same product the link sells, and it comes ON TOP of the item's quantity. "Buy one, get one free" is the item with quantity 1 and a `free_gift` of the same variant: the cart holds 2 and one is free. Quantity 2 with the same gift is "buy two, get a third free" (3 in the cart). The buyer keeps the free one only while the cart holds the link's own quantity plus the gift.

For "spend more, get more", use one tier per step with `cart_total` and rising `min` values.

### What a promotion counts and lands on

`applies_to` on the promotions decides which products count toward a condition and where an order discount lands:

- `entire_order`: everything in the cart.
- `link_items`: the link's own products, not what the buyer adds.
- `chosen_products` with `chosen_variant_ids`, or `chosen_collections` with `chosen_collection_ids`: only those.

One `order_discount` can land somewhere else than the rest: give that reward its own `applies_to`, with `variant_ids` or `collection_ids`. "10% off the order, and 30% off these two products" is two rewards, the second with its own target.

Things to know before choosing a collection:

- It must be published to the Checkout Links sales channel, with its products. One that is not counts for nothing, without an error.
- A set of collections with more than 500 products in all counts for nothing. Use a smaller collection.
- Two order discounts of the same size in tiers that both match apply once, even with different targets. Give them different sizes when both should show.

### Stores that sell in several currencies

A `cart_total` threshold and a fixed `amount` are in the store's own currency. A buyer paying in another currency is held to the amount converted at the day's rate, which gives odd numbers like 46.27. To set a round one, add it per currency: `min_by_currency: {"EUR": 45}` on the tier, `amount_by_currency: {"EUR": 9}` on the discount. Only ask about this when the user says the store sells in more than one currency.

## The popup

The popup is the page a buyer sees before checkout, as a list of blocks in order. A logo, the cart, the summary and the checkout button are always there.

- `callout`: a message. `countdown`: a timer, its text must contain the word timer between double curly braces, a space on each side, where the time goes; `until: "minutes"` counts from when the buyer opens the link, `until: "link_end"` counts to the link's end time.
- `upsells`: more products to add, from chosen variants, a collection (`find_collections` for its id) or the store's recommendations (`recommendations`: `related` or `complementary`), with an optional `discount_percentage`. With chosen variants, the block also takes a list with one entry per product, for how that product is sold: its own `discount` (a percentage or an amount), the fewest and most a buyer may add, and how it is sold when the product has purchase options. It is the whole list: a product left out has no limits. `show_variants_separately` lists each variant as its own product.
- `kaching_bundles`: a bundle deal from the Kaching Bundles app, for a store that uses it. Give the `product_id` the deal is on (from `search_products`); `deal_block_id` picks one of several deals. The deal becomes the popup's cart: a popup with this block shows neither the link's own cart items nor any `upsells` block. If the product has no deal in that app, the buyer reads "This bundle is no longer available." So only add it when the user says they use Kaching Bundles and names the product, and open the link afterwards to see the deal is there.
- `progress_bar`: how far the buyer is from each promotion tier ("Add 2 more to get free shipping"). It shows the link's own tiers, so it needs promotions with at least one tier; without them it shows nothing, and the save says so.
- `image`, `consent` (a checkbox the buyer must tick), `skip_button` (a second button that goes to another address).
- `popup: null` removes the popup; the link then goes straight to checkout.

To change a popup, read it with `get_link`, change the list and send all of it back. Sending a block's text back exactly as it was read leaves its formatting alone.

### Text

The text of a callout, a countdown and a consent block is written a line per paragraph, with a few marks: a line starting with `## ` is a heading and `### ` a subheading, `- ` a bullet, `1. ` a numbered point; `**words**` are bold, `*words*` italic, and a link is its words in square brackets with the address straight after in round ones (an address that starts with https, or a path on the store). A short callout needs none of them: one plain sentence reads best. Text read from `get_link` uses the same marks.

### Colours

A callout, a countdown and the progress bar take a `style`: a named one (`default`, `red`, `orange`, `purple`, `green`, `blue`; the progress bar also `plain`) or `custom`. With `custom`, give `background_color`, `text_color` and `border_color` (the bar also `fill_color` and `track_color`) as `#rrggbb`. A named style sets all its colours itself, so a colour sent with one is refused. `border` and `dotted_border` switch the line around it. The checkout button has its own `color` and `text_color`.

When the user gives brand colours, use `custom` on the blocks that should carry them rather than picking the nearest named style.

### The progress bar's words

The bar writes its own sentences from each tier. To replace them, give `tier_labels`: one entry per tier with the tier's `id` from the link's promotions, `locked` (before the tier is reached) and `unlocked` (once it is). A tier made in the same call has no id yet: save the promotions first, read the ids with `get_link`, then label them.

### Another language

The popup's fixed words (Add, Sold out, Subtotal, Total and so on) are in English unless translated. `translations` in `popup` takes them by label; a label left out stays, and `null` puts the English word back. To translate a popup, send every label in the user's language in one call, without `blocks`, and translate the text of the blocks themselves (callouts, the button) as a separate change to the blocks. `countdown_units` is four words for days, hours, minutes and seconds, like `d h m s`.

## The seller's page

Every seller has a public page that lists the links they choose to show. A link is not on it unless `on_page` is true, so email offers, one-time links and links for one person stay private by default.

- Before putting a link on the page, check what a visitor will read: the page shows the link's share title and text (`title` and `description` in `preview`), and falls back to the link's own name, which is often the seller's shorthand. Set a clear title first.
- A link with a passcode shows on the page marked as needing a code. A child link and a template cannot be on the page.
- Ask before putting a link on the page when the user did not ask for it: it makes the offer public.
- The page itself (its name, pictures, the order of its links, what it says of each) is changed with `update_page`: see the set-up-the-page skill.

## The QR code

`get_link_qr` returns the link's QR code as a picture (PNG), or as SVG text with `format: "svg"` when it is going to print. It holds the link's address by its shortcode, so it keeps working if the link's path is changed later.

Its look is set on the link with `qr` in `update_link`: `style` (`square`, `dots`, `rounded`, `extra-rounded`, `classy`, `classy-rounded`) and `color`. Keep the colour dark: a pale code on a white background does not scan. After changing the look, get the code again and show it.

Scans show in the link's results like any other opening of the link.

## The page's stylesheet

`page_css` is CSS for the link's page, for stores that have custom CSS switched on. A store that does not is told so when the save is refused; nothing can be done about that from here.

- Prefer a block's own option where there is one (a callout's `style`, the checkout button's `color`). Use the stylesheet for the rest.
- It is the whole stylesheet: read it with `get_link`, change it, and send all of it back. `null` removes it.
- CSS only: no tags, no backslashes, no bringing in another stylesheet, and a picture only as inline data, never from an address. Anything else and the whole stylesheet is refused.
- Use the class names and block attributes that the description of `page_css` in `update_link` lists. Never guess one.
- Colours set on a block are inline styles: a rule has to be marked important to win over them.

## After a change

Say what changed in one or two sentences and give the link's address. Do not paste the whole link back unless asked.
