---
name: personal-links
description: Make a Checkout Links link that is one customer's own. Use for a reorder link, a link back to a checkout a customer left, a link that opens with a customer's details already filled in, or when the user names a customer by name or email and wants a link for them.
---

# A link for one customer

Any link becomes one customer's own by adding that customer's shortcode to the end of its address, as a query value named `c`. Opened that way, checkout already has the customer's email and delivery details filled in.

## Finding the customer

`find_customers` with a name or an email returns up to 10 matches: name, email, how many orders they have placed, and the shortcode. With `link` set to a link's shortcode, each match also comes with that link's finished address.

- Search by email when the user has it: it finds one customer. A name can match several.
- When there are several matches, show them (name, email, number of orders) and ask which one. Never pick for the user.
- A customer's own address is for that customer alone. Whoever opens it sees their details at checkout, so do not put it anywhere others can open it, and say so when handing it over.
- Use the shortcode from `find_customers` only. Never put anything else in the `c` value.

## Reorder links and abandoned-checkout links

A smart link fills the cart from the customer who opens it:

- `smart_link: {prefill: "last_purchase"}`: what they ordered last. A reorder link.
- `smart_link: {prefill: "abandoned_checkout"}`: the checkout they started and left, with the codes they had entered.

Set it with `create_link` or `update_link`. Such a link may have no items of its own: the cart comes from the customer. Items it does have are added as well.

What to tell the user before they send one out:

- It only does its work with the `c` value on the address. Opened without it, a reorder link with no items of its own is an empty cart.
- Only products that can still be bought are added. A customer with no earlier order, or no checkout left behind, gets the link's own items only.
- One link serves every customer: the link is the same, the `c` value differs. Make the link once, then get each customer's address with `find_customers` and `link`.

For a mailing to many customers, use the store's email tool: with Klaviyo connected, every profile carries the customer's shortcode, and the email fills it in. `find_customers` is for a handful of people named in the conversation.

`smart_link: null` makes it an ordinary link again, which then needs items.

## Checking

Read the link back with `get_link`: `smart_link` shows what the cart is filled from. Give the user the personal address, the customer it is for, and the reminder that it is theirs alone.
