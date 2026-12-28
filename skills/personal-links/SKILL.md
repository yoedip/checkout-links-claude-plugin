---
name: personal-links
description: Make a Checkout Links link that is one customer's own. Use for a reorder link, a link back to a checkout a customer left, a link that opens with a person's email, name and shipping address already filled in, or when the user names a customer by name or email and wants a link for them.
---

# A link for one customer

Any link becomes one customer's own when its address ends in that customer's part: a question mark, the letter c, an equals sign, and the customer's shortcode. `find_customers` with `link` gives the finished address. Opened that way, checkout already has the customer's email and delivery details filled in.

## Finding the customer

`find_customers` with a name or an email returns up to 10 matches: name, email, how many orders they have placed, and the shortcode. With `link` set to a link's shortcode, each match also comes with that link's finished address.

- Search by email when the user has it: it finds one customer. A name can match several.
- When there are several matches, show them (name, email, number of orders) and ask which one. Never pick for the user.
- A customer's own address is for that customer alone. Whoever opens it sees their details at checkout, so do not put it anywhere others can open it, and say so when handing it over.
- Use the finished address from `find_customers` or `get_prefilled_url`. Never write the customer's part of it yourself.

## Someone who is not a customer yet

`get_prefilled_url` takes a link and what the user knows of the person (email, name, shipping address) and returns the link's address with those details in it. Checkout opens with them filled in, and the person can change them.

- Try `find_customers` first when the person may have bought before: a customer's own address does not show their details in it.
- Send only what the user gave. Never guess a missing part of an address. An address needs its country.
- Use what it returns exactly as it is. Changing or shortening it by hand can lose some of the details.
- The details can be read in that address by anyone who has it. Say so when handing it over, and that it is for that person alone.
- It takes no phone number: the checkout asks for that itself.
- It fills in who is buying, not the cart: a reorder link opened this way adds no earlier order.

## Reorder links and abandoned-checkout links

A smart link fills the cart from the customer who opens it:

- `smart_link: {prefill: "last_purchase"}`: what they ordered last. A reorder link.
- `smart_link: {prefill: "abandoned_checkout"}`: the checkout they started and left, with the codes they had entered.

Set it with `create_link` or `update_link`. Such a link may have no items of its own: the cart comes from the customer. Items it does have are added as well.

What to tell the user before they send one out:

- It only does its work with the customer's part on the address. Opened without it, a reorder link with no items of its own is an empty cart.
- Only products that can still be bought are added. A customer with no earlier order, or no checkout left behind, gets the link's own items only.
- One link serves every customer: the link is the same, the customer's part differs. Make the link once, then get each customer's address with `find_customers` and `link`.

For a mailing to many customers, use the store's email tool: with Klaviyo connected, every profile carries the customer's shortcode, and the email fills it in as the customer's part of the address, written as above. `find_customers` is for a handful of people named in the conversation.

`smart_link: null` makes it an ordinary link again, which then needs items.

## Checking

Read the link back with `get_link`: `smart_link` shows what the cart is filled from. Give the user the personal address, the customer it is for, and the reminder that it is theirs alone.
