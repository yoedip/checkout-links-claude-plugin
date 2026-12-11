---
name: link-per-person
description: Make many Checkout Links links from one, each with its own address and numbers. Use for a link per influencer, affiliate, sales rep, customer or event, for a batch of one-time links, or when the user wants to compare how each person's link did.
---

# A link per person

When the user wants links that are the same except for a name or a number, do not make them one by one. Make ONE link as it should be, the parent, then make child links from it. A child link is a real link with its own address, its own usage limit and its own numbers, copied from the parent.

## Steps

1. **Build the parent** with `create_link`, exactly as each person's link should be: items, limits, promotions, popup.
2. **Write placeholders on the parent** where each link should carry its own name. A placeholder is its name inside double curly braces, spelled as the tools' own descriptions show. Each child fills them with its own values:
   - `link_name`: the child's name, as given ("Anna Berg"). For text a buyer reads, such as a popup callout: "Anna's picks for you".
   - `link_slug`: the name in lower case with dashes ("anna-berg"). For a UTM value or an order tag, so orders can be told apart.
   - `link_number`: a numbered child's number.
   - `link_` and the name of a value of your own, given per link (see step 4).

   Placeholders work in popup text, order tags, UTM values and the preview text.
3. **Show the parent to the user** and get a yes before making the children. A mistake on the parent is copied into every child.
4. **`create_child_links`**, up to 25 per call; call again for the rest.
   - `names`: one link per name. The usual choice for people.
   - `links`: when each link has values of its own: `{name: "Anna Berg", values: {handle: "@anna"}}` fills the `link_handle` placeholder.
   - `count`: that many numbered links, for a batch nobody needs to name. With `number_values`, the named tracking values get each link's number too, so a parent tag `gift` becomes `gift-1`, `gift-2`.
5. **Give the user the list**: each name with its link's address. For more than a handful, a table.

## One-time links

For links that each work once (a gift, a replacement, a private offer), set `usage_limit: 1` in `access` on the parent before making the children. Each child has its own limit, so one being used does not close the others. A used child shows as `used` in `find_links` with `parent`.

## Changing them later

Change the parent with `update_link`, then call `update_child_links` to write the parent over the children. It does 25 per call: while `done` is false, call again with the `cursor`. It replaces any change made on a single child, so confirm first if the user has edited children by hand. Each child keeps its own address, number and placeholder values.

## Seeing how each one did

- `find_links` with `parent` lists the children with each one's status and number of orders: the quick answer to "who sold the most".
- `get_link_stats` on the parent adds all children in, with the parent's own numbers under `own`. On a child, it gives that child alone.
- When orders are marked with the `link_slug` placeholder, the `sources` in the parent's statistics split the sales per person.

A child link cannot have child links of its own.

## Switching many off, on or away

`change_child_links` pauses, resumes or deletes a link's child links: the ones named in `shortcodes`, or all of them, a batch per call (call again with the `cursor` returned until `done` is true).

- Pause when a campaign is over and the links may be used again; a paused link's address stops working until it is resumed.
- Resuming a one-time child link that was used lets it be used once more.
- Delete only when the user asks for it: a deleted link cannot be brought back, and its numbers stay in the parent's results without a name.
