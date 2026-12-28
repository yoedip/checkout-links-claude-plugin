# Checkout Links

Make links that take buyers straight to your store's checkout with the cart already filled, and see which link sold.

This plugin connects Claude to your Checkout Links account and adds the know-how for the work that is slow by hand:

- **build-a-link**: a link for a product or a whole cart, its tracking, limits and the page shown before checkout.
- **link-per-person**: a link for each creator, sales rep or customer, made from one link.
- **personal-links**: a reorder link, or a link that is one customer's own.
- **plan-a-launch**: a presale, a drop or a limited offer, with a start, an end and who may open it.
- **set-up-the-page**: your public page: what is on it, how it looks, its address.
- **set-up-the-store**: what your links depend on in the store: products a link can sell, and the store-wide switches.
- **read-link-results**: clicks, orders and what buyers paid, per link and per source, and reports split any way you ask.
- **fix-a-link**: why a link is not working or not selling.
- **get-started**: the first connection.

## What Claude can do with it

Everything the plugin does goes through one server, run by Checkout Links. It works on one store: the one you connect when you sign in. On the sign-in page you choose whether Claude may make changes or only read. With "only read", none of the tools under "Creates, changes and publishes" and "Deletes" are offered.

### Reads

- **find_links**, **get_link**, **get_link_qr**: your links, how they are set up, and their QR codes.
- **get_link_stats**, **get_store_stats**: clicks, orders and what buyers paid.
- **run_report**, **find_reports**: any figures of your links as a table (by channel, device, country, campaign and more, compared with an earlier period), and the reports saved in Checkout Links.
- **get_page**, **get_page_qr**: your public page and its QR code.
- **search_products**, **find_collections**, **find_discount_codes**, **get_store**: your store's products, collections, discount codes, currencies and order tags.
- **check_products**: whether a link can sell each product, and why not.
- **find_customers**: your store's customers by name or email: name, email, number of orders, and the code that makes a link that customer's own.
- **get_prefilled_url**: a link's address with one person's email, name and shipping address in it, as you typed them, so checkout opens with them filled in. Nothing is saved.
- **connect_store**: gives a link for connecting a store. Nothing is connected until someone signed in to that store's Shopify admin opens the link and presses Connect.

### Creates, changes and publishes

Only when you allowed changes at sign-in.

- **create_link**, **duplicate_link**, **create_child_links**: make new links. A link that is switched on is public: anyone with its address can open it.
- **update_link**: changes a link: what it sells, its tracking, its limits, what a buyer gets, the page shown before checkout, and whether it is switched on.
- **update_child_links**: writes what a link sets over all of its child links, replacing changes made on a child link itself.
- **change_child_links**: pauses child links, switches them on again, or deletes them (see Deletes).
- **change_link_path**, **change_page_handle**: change a link's address, or the address of your public page. The old address stops working at once.
- **save_report**: saves a report in Checkout Links under a name, or changes the name or content of one you saved.
- **update_page**: publishes to your public page: what is on it, how it looks, and whether the page is live.
- **publish_products**: publishes products and collections to your store's Checkout Links sales channel, so a link can sell them. It changes nothing about the products themselves.
- **set_up_store**: switches on, for the whole store, Checkout Links' discount and the checkout rule behind "once per customer". It cannot switch either off.
- **reset_link_usage**: clears what a link's limit has counted, so the link can be used again. The cleared count cannot be brought back.

### Deletes

Only when you allowed changes at sign-in.

- **delete_links**, and **change_child_links** when asked to delete: delete links for good. Their addresses stop working at once and they cannot be brought back.
- **delete_reports**: deletes saved reports for good. The figures they showed are not touched.

### What it cannot do

- It sends nothing: no email, text or other message goes to your customers or to anyone else.
- It takes no payment and moves no money: no charges, refunds or payouts. Buyers pay in your store's own checkout.
- It does not change who has access: it cannot add or remove people on your store or on your Checkout Links account, and it cannot change what the connection itself is allowed to do.
- It cannot change or delete your products, orders or customers.

## What you need

A Shopify store. Sign in with any email. If Checkout Links is not connected to your store yet, the sign-in page asks for the store's myshopify address and opens Checkout Links in your Shopify admin (adding it to the store first if needed), where you press Connect; then you finish on the sign-in page. An email that is already on the store's account (in the Checkout Links app: MCP, in the side menu) is offered that store at once.

## Signing in

The first time Claude uses Checkout Links it opens a sign-in page. Enter your email, then the six-digit code sent to it, and choose whether Claude may make changes or only read. Buyers always check out in your store's own checkout; Checkout Links never takes a payment and cannot change your products.

## Help

The guide, the support team and the privacy policy are on the Checkout Links website, under Help and in the footer. In the Checkout Links app, open Help in the side menu.
