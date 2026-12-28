---
name: plan-a-launch
description: Set up a Checkout Links link for a launch or a limited offer. Use for a VIP presale, early access, a product drop, a pre-order, a flash sale with an end time, a limited number of orders, or a link only some customers should be able to open.
---

# Plan a launch or a limited offer

A launch link is an ordinary link with limits on when, how often and by whom it can be used. Find out what the user means before building; these are the questions that change the link:

- **When** does it open and close? Times are the store's own time unless the user gives another zone.
- **Who** may use it: anyone with the link, or only people given a passcode?
- **How many** orders in total, and may one customer order more than once?
- **What** does a buyer get for ordering through it?

Ask only for what the user has not already said.

## Building it

Create the link with `create_link` (see the build-a-link skill for products and promotions), with `access` set:

| The launch needs | Set |
|---|---|
| Opens at a time | `starts_at` in `access`, like `2026-11-27T09:00` (store time). Before that the link takes no orders |
| Closes at a time | `ends_at` in `access` |
| Only N orders | `usage_limit` in `access` |
| One per customer | `once_per_customer: true` in `access` |
| Invited people only | `passcode` in `access`: four digits, sent to the invited people with the link |

Add urgency on the page before checkout with a `countdown` block in the popup: `until: "link_end"` counts down to the link's end time, so the timer and the limit can never disagree. Its text must contain the word timer between double curly braces, a space on each side, where the time goes: "Early access ends in" and then the timer.

For a pre-order or a deposit, the product needs that purchase option in the store first. `search_products` lists a product's purchase options; pass the one wanted as the item's `purchase_option_id`.

## Common shapes

- **VIP presale.** One link with a passcode, a start time a day before the public launch and an end time at the launch. A callout in the popup that says who it is for.
- **Early access per customer.** A parent link with `usage_limit: 1` and child links, one per customer (see the link-per-person skill). Each customer's link works once.
- **Drop with limited stock.** `usage_limit` at the number of units, `once_per_customer: true`, a countdown to the end.
- **Public launch after a presale.** A second link without the passcode, starting when the presale ends. Two links keep the numbers of the two phases apart.

## Before the user shares it

1. Read the link back with `get_link` and say, in plain words, when it opens and closes, who can open it and how many orders it takes. Give times in the store's time and name the zone.
2. If the link has not started, say that it takes no order until then, so the user is not surprised when testing.
3. Mention any `warnings` from the save.

## After the launch

`get_link_stats` gives clicks, orders and what buyers paid. A link whose usage limit is reached, or whose end time has passed, stops taking orders by itself; nothing needs switching off.

## A limit that has been reached

`get_link` shows how much of a limit is used, in `access`: `uses` beside `usage_limit`, and `customers_used` on a once per customer link. A link that reached its limit is switched off.

- To sell more through the same link, raise `usage_limit` with `update_link` and switch the link on again (`active: true`).
- To start the count again, `reset_link_usage` with `reset: "uses"`; with `reset: "customers"` the customers who used a once per customer link may order again. The count cleared cannot be brought back, so say what it was first. Neither switches the link on.
- Once per customer only holds while the store's checkout rule is on: see the set-up-the-store skill.

