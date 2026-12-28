---
name: set-up-the-page
description: Build or change the seller's public page, the one address that lists their links. Use when the user wants a page for their bio, asks what is on their page, wants links added, removed or reordered on it, or wants its name, pictures, social icons, questions, look or address changed.
---

# The seller's page

Every seller has one public page, at an address that ends in their handle: a name and a picture at the top, a row of social icons, the links the seller chose to show, links to other places, and questions at the foot. It is what goes in a social bio. A link is NOT on the page unless it was put there.

- `get_page` shows the page as it is. Start here: everything else is a change to what it returns.
- `update_page` changes it. Only what is sent changes.
- `get_page_qr` gives the page's QR code as a picture.
- `change_page_handle` changes the address.

## The lists are whole lists

`links`, `socials`, the `links` of `elsewhere` and the `items` of `questions` are each sent as the WHOLE list, in the order the page shows them. To add one thing, read the page, add it to the list and send the list back; sending only the new thing takes the others off. To reorder, send the same things in the new order.

## A first page

1. `get_page`. If it says nothing is on the page yet, the address answers nothing until something is set.
2. Ask what the page is for and what should be on it, unless the user said. Do not invent social addresses, a bio or answers: ask, or use what the user gave.
3. `find_links` for the links that could go on it. Only a link that is active, not ended, and neither a template nor a child link can be on a page.
4. One `update_page` with the name, a one-line bio, the links in order, and whatever else the user gave.
5. Give the user the page's address, and say what is on it.

## Pictures and the look

- `avatar` is the round picture, `hero` the picture across the top, `logo` stands in the name's place. Each is the https address of an image the user gives; there is no upload here.
- `header`: `classic` shows the avatar and the name, `modern` puts the hero across the top.
- `look`: `light`, `dark`, or `picture`, where the whole page takes the colour of its picture. The picture look needs that colour: send `avatar_color` or `hero_color` with the picture, as the picture's main colour. If you cannot see the picture, ask the user for the colour or use `light` or `dark` instead. Without a colour the page shows as light, and the answer says so.

## What the page says of a link

Each link on the page shows a title and a line under it. They are the link's own share title and description unless the page has its own: set `title` and `description` on the link's entry in `links`. They change only the page; the link itself, and how it looks when shared, stay as they were (that is `preview`, in `update_link`). Send `null` to go back to the link's own words.

## Icons and other links

- A social icon leads to a full https address, a mail address (for `email`), or a profile name with its at sign on a platform that has profiles.
- `elsewhere` is for places that are not Checkout Links links: the store, a collection, a contact address. Each needs a title and an https or mail address.

## Taking the page down, and its address

- `live: false` takes the page down for visitors; `live: true` puts it back. Nothing on it is lost.
- `change_page_handle` breaks the old address at once, for the page and for every link opened under it. Say so and ask before calling it. It is refused while the page is live: switch the page off, change the handle, switch it on again. If the handle is taken, offer close alternatives.

## Numbers

`get_page` with `days` adds the page's views, and the clicks and orders of the links on it. The clicks and orders are the links' own, wherever they were opened, not only from the page: say so when reporting them. For one link's figures, see the read-link-results skill.
