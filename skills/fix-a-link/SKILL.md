---
name: fix-a-link
description: Find out why a Checkout Links link is not working or not selling. Use when a link shows an error or an unexpected page, a buyer cannot check out, something promised by the link does not apply at checkout, or a link gets clicks but few orders.
---

# Why is this link not working, or not selling?

Work from the link itself to its numbers. Read first, change nothing until the cause is known.

## 1. Read the link

`get_link` with its shortcode. If the user gave a name or an address instead, `find_links` with `search` finds it. Check, in this order:

| What `get_link` shows | What the buyer sees | Fix |
|---|---|---|
| `active` is false | The link does not work | `update_link` with `active: true`, after asking why it was off |
| `starts_at` in `access` in the future | Not started yet | Wait, or move the start |
| `ends_at` in `access` in the past | Ended | Move or remove the end |
| `usage_limit` in `access` set | Stops after that many orders. A link switched off with a limit set has probably reached it | Raise the limit and switch it on |
| `once_per_customer` in `access` | A returning customer is refused | Expected; say so |
| `passcode` in `access` | A code is asked for | Give the buyer the code, or remove it |
| No `items` | An empty cart | Add items |

Schedule times from `get_link` are in the store's own time, with the zone named in `timezone` in `access`. Compare them with the time now in that zone, not the user's.

## 2. Check the products

`search_products` for each product on the link. A product that is out of stock, no longer active, or deleted cannot be bought through the link. A product marked `requires_purchase_option` needs one on its item.

## 3. Something promised does not apply

- Read the link's `promotions`: is `enabled` true, and does the tier's condition match the cart the buyer had? A `cart_total` condition is in the store's currency.
- `applies_to: "link_items"` counts only the link's own products, not what the buyer added.
- A `discount_code` reward needs that code to exist and be valid in the store.
- When a save returns the warning that discounts are switched off for the store, nothing on any link will apply until they are switched on for the whole store. Say so, and ask before doing it: the set-up-the-store skill says how, or the merchant does it in the Checkout Links app, in its list of features.

## 4. It works but does not sell

`get_link_stats`:

- **No clicks.** Nobody is opening it. The link is not the problem; where it is shared is.
- **Clicks, no orders.** Open questions for the user: is the price or shipping a surprise at checkout, is the popup asking for too much before checkout, are the products in stock? Compare with another link of the store selling the same product.
- **Orders, but fewer than hoped.** Look at `sources`: one source may carry all the orders.

Be honest about what the numbers can show. They say where buyers stop, not why; offer a cause as a possibility, not a finding.

## Reporting back

Say what is wrong in one sentence, then what would fix it, and ask before changing anything the user did not ask to have changed. If nothing is wrong with the link, say that plainly.

## When the cause is the store, not the link

Some things a link depends on are set once for the whole store: whether what links give applies at all, whether a limit of one order per customer holds, and whether a product can be sold through a link. `get_store` shows the first two; the set-up-the-store skill says how to put each right.

## When the link is right and it still fails

If the link itself, its products and the store all check out and a buyer still cannot get through, or a tool's answer contradicts what the user sees in their store, that is for the Checkout Links team: tell the user what was checked, and that they can write to the team with it, from Help in the Checkout Links app's side menu.
