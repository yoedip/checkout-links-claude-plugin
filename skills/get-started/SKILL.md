---
name: get-started
description: Set up Checkout Links for the first time, or explain what it does. Use when the user has just connected Checkout Links, asks what they can do with it, cannot sign in, or has no Checkout Links account yet.
---

# Get started with Checkout Links

Checkout Links makes links that take a buyer straight to a store's own checkout, with the cart already filled, and shows which link sold. The seller shares a link in an email, an ad, a chat or a QR code; the buyer lands in checkout on the seller's own domain.

## If the tools are not connected yet

The user signs in with an email address: signing in sends it a six-digit code, and there is no password. Any email works; one that has no Checkout Links account gets one.

- **No code arrives.** Check the spam folder, then ask for a new code on the same page. An address can ask a few times an hour.
- **They already use Checkout Links.** Signing in with an email that is on the store's account (in the Checkout Links app: MCP, in the side menu) offers that store on the sign-in page.
- **They have no checkout connected, or want another one.** The sign-in page asks for it ("Connect your checkout", or "Connect another checkout" under the buttons): they type the store's myshopify address (the one Shopify gave the store, which ends in "myshopify dot com"), open the page it gives them in their Shopify admin, press Connect there, and come back to the sign-in tab to finish. If the app is not on the store yet, Shopify adds it and the app runs a short setup first; the sign-in page then opens it again.

A connection is either read-only or may make changes: the user ticks "Allow changes" when approving it. A read-only connection has no tools for creating or changing links at all. If the user asks for a change and those tools are missing, tell them to connect again and allow changes.

## If no store is connected yet

When a tool answers that no store is connected to the account, the user chose to connect without a checkout on the sign-in page. Connect it with them:

1. Ask for the store's myshopify address: the name Shopify gave the store, followed by "myshopify dot com". Their own domain is not enough; the myshopify address is in the Shopify admin under Settings → Domains.
2. Call `connect_store` with it and give the user the link it returns. It works for an hour.
3. The link opens Checkout Links in their Shopify admin. If the app is not on the store yet, Shopify asks to add it and the app runs a short setup; after that they open the same link again.
4. The page shows this tool and their email. They press Connect.
5. Call `connect_store` again: it answers with the connected store, and every other tool works from then on with no new sign-in.

A tool works with one store. If `connect_store` answers that the tool is already connected to a different store than the one the user wants, they connect the AI tool again and choose "Connect another checkout" on the sign-in page.

Tell the user to press Connect only on a link they asked for themselves. Only someone who can open the store's admin can reach that page, which is why it is the step that proves the store is theirs: there is no way round it, and no other tool does anything until it is done.

## First steps once connected

1. Call `find_links` to see what the store already has. Say how many links there are and name a few, so the user knows the connection works.
2. Ask what they want to sell or share, unless they already said.
3. To make a first link, find the product with `search_products`, then `create_link` with a name and the variant. Give the user the link's `url`: that is what they share.
4. Offer one next step that fits what they said, not a list of every feature: a link per person, a launch with a start time, or a look at how a link has done.

## What to tell the user it can do

- Make a link for one product or a whole cart, with quantities set.
- Mark every order from a link (UTM values, a ref, order tags) so they can see where sales came from.
- Limit a link: a start and end time, a number of orders, once per customer, a four-digit passcode.
- Show a page before checkout (the popup) with a message, a countdown or more products to add.
- Make many links from one, each with its own name and numbers (child links).
- Report clicks, orders and what buyers paid, per link and per source.
- Build the seller's public page, one address for a social bio that lists the links they choose (the set-up-the-page skill).
- Check the store itself: which products a link can sell, and the store-wide switches links depend on (the set-up-the-store skill).

Keep the answer to what the user asked. Do not recite this list unprompted.

## When Checkout Links cannot do what was asked

Say so plainly: what cannot be done here, and the nearest thing that can. Do not work around a missing setting by saving something else and calling it done. A question about an order, a bill or the user's account, and anything they want Checkout Links to know, goes to the Checkout Links team from the user themselves: Help, in the Checkout Links app's side menu, is where they write to it.
