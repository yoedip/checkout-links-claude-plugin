---
name: set-up-the-store
description: Check and prepare the store behind Checkout Links. Use when a product cannot be found or added to a link, when something a link gives does not apply at checkout, when a limit of one order per customer does not hold, or when the user asks which currencies, collections, codes or order tags the store has.
---

# The store behind the links

A link works on top of the store. Three things on the store decide whether a link does what it says, and each can be checked and put right here, without opening the app.

- `get_store` shows the store: its address, its currency and the other currencies buyers can pay in, its most used order tags, and the two switches below.
- `set_up_store` switches them on.
- `search_products` with `unpublished: true` lists products a link cannot sell yet; `publish_products` makes them sellable.
- `find_collections` and `find_discount_codes` look up what a link's promotions and popup refer to.

## A product is missing

`search_products` only lists what a link can sell: active products on the store's Checkout Links sales channel. When the user names a product and the search does not find it:

1. `search_products` with `unpublished: true` and the product's name.
2. If it is there, say so, and ask before publishing: it changes where the store offers the product, not the product.
3. `publish_products` with its id, then `search_products` again for its variant ids.

A product that is a draft or archived is not listed either way: it has to be made active in the store first. A bundle's parent product cannot be sold through a link even when published.

A collection needs the same: `find_collections` shows `published` for each, and `publish_products` takes `collection_ids`. Publishing a collection does not publish the products in it.

## What a link gives does not apply

- `discounts: "off"` in `get_store`: every link's discounts, free gifts and free shipping are saved and do nothing at checkout. `set_up_store` with `discounts: true` switches them on for the whole store. A save says so in `warnings` when this is the case.
- `once_per_customer_rule` not `on`: a link's once per customer limit is saved and customers can still order again. `set_up_store` with `once_per_customer_rule: true` switches the store's checkout rule on. It never stops a checkout when it cannot do its work.

Both are store-wide and stay on. Say what will be switched on before doing it when the user did not ask for it.

## Amounts in other currencies

A fixed amount (an item's discount, an order discount, a spend threshold) is in the store's own currency, and a buyer paying in another gets it converted at the day's rate. To set the amount per currency, read `other_currencies` from `get_store` and give `amount_by_currency`, like `{"EUR": 9}`. Only currencies the store sells in mean anything.

## Collections, codes and tags

- `find_collections` gives the id a promotion's scope or a popup's upsells take.
- `find_discount_codes` lists the store's own codes with what each gives and whether it is active. A link can only use a code that exists in the store.
- `order_tags` in `get_store` are the tags the store already uses: prefer one of them over a new spelling of the same word.
