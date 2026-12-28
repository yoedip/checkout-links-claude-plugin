---
name: read-link-results
description: Report how Checkout Links links have performed. Use when the user asks which link sold, how many clicks or orders a link got, where the sales came from, how a campaign or an influencer did, wants links compared, asks for figures by channel, device, country or campaign, or wants a report made or saved.
---

# Read a link's results

`get_link_stats` answers for one link over a number of days (30 unless `days` is given, up to 400).

## What the numbers mean

- `clicks`: times the link was opened.
- `orders`: orders placed through it.
- `order_total`: what the buyers paid, after discounts, with shipping and tax, in the store's currency. It is not the store's net sales figure; say "what buyers paid" rather than "revenue" or "net sales".
- `conversion_rate`: orders per click, as a fraction. 0.04 is 4%.
- `sources`: the orders split by the UTM values and `ref` each order carried. An order with none of them is listed without a source.
- `renewals`: a subscription's later charges. They are counted apart and are not in `orders`.
- For a link with child links, the numbers include every child, and the link's own are under `own`.

## Two things that mislead if left unsaid

- **Orders are only counted from a certain day**; clicks go further back. When the window starts earlier, the answer says so with `sales_counted_since` and `clicks_since_sales_counted`, and `conversion_rate` is over those days only. Say this when it applies, or a long window will look as if the link sold almost nothing.
- **Few clicks, shaky rate.** With under about a hundred clicks, give the counts and do not draw a conclusion from the rate.

## Answering common questions

- **"Which link sold the most?"** `find_links` to list the links, then `get_link_stats` for the ones that matter. Do not call it for every link of a large store: ask which campaign or period the user means, or take the most recently changed ones and say that is what you did.
- **"Where did the sales come from?"** The `sources` of the link. If every order has no source, the link has no tracking values: offer to set `tracking` on it with `update_link`, and say that only orders from then on will carry it.
- **"How did each influencer do?"** `find_links` with `parent` gives each child link's order count at once. For money per person, `get_link_stats` on the children that matter.
- **"Is it getting better?"** Call `get_link_stats` twice with different `days` (7 and 30, say) and compare the daily averages.

## Presenting

Lead with the answer to the question asked, in one sentence, then the figures. Use a table when comparing three or more links. Give money with the store's currency. Do not report a figure the tool did not return, and do not estimate one.

## The whole store

`get_store_stats` answers for every link together: the store's clicks, orders and `order_total` over the window, and its links ranked by `orders`, `order_total` or `clicks` (`rank_by`). Use it for "what are my best links", "how did the week go" and to pick which links to look at one by one with `get_link_stats`.

- A link's child links are counted on the link, so a batch of one-time links is one line.
- `by_day: true` adds each day's numbers: use it for a trend, not for a total.
- A line marked `deleted` is a link that no longer exists but had clicks or orders in the window.
- As with one link, a window that starts before orders were counted gives `sales_counted_since` and no rate.

## Reports: any figures, split any way

`run_report` answers what the two tools above do not split by: channel, device, country, browser, referrer, ad platform, campaign, popup, why clicks ended. It also compares with an earlier period. Its `query` input describes the whole language. For one link's or the store's plain totals, `get_link_stats` and `get_store_stats` are shorter.

- **A ready-made report may already be it.** `find_reports` lists them with their queries: run one by its id or name, or take its query and change it.
- **"Sales"** is `sales`: what buyers paid, the same figure as `order_total`. Use `net_sales` only when the user asks for net sales, and say which one it is.
- **Which channel, device or country an order came from** is known only when its click is. The row with an empty value is the orders and clicks where it is not: show it as "Unknown", do not leave it out.
- **`notes`** says when part of the period is from before a figure was counted. Pass it on.
- **`more: true`** means there were other rows. The totals still cover all of them. Over time, a note says from which day the rows are, or at which day a LIMIT of the query stopped them.
- **An account with several checkouts** has them added together, in one currency. Split by `checkout` to tell them apart.
- **A query that is refused** says which word is wrong and often the one that was meant: correct it and run it again.

## Saving a report

When the user wants to keep a report, `save_report` with a name and the query puts it under Reports in Checkout Links, where everyone on the account sees it. Give the user the address it returns. Run the query first, so what is saved is what they saw. To change one, name it in `report`: its old query is written over. `delete_reports` deletes saved reports for good, so name them and get a yes first.
