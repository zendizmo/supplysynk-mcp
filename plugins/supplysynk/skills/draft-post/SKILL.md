---
name: draft-post
description: Draft a social post for the shop about a product, a new arrival or something to sell through. Use when the user asks for a post, a caption, or help promoting an item on Instagram, Facebook or WhatsApp.
argument-hint: "[what to post about]"
---

# Draft a post

1. If you haven't yet in this conversation, call `get_business_skill` for how the shop talks about itself.
2. Settle what it's about. If the user has no idea in mind, call `list_merch_suggestions` and offer two or three options with the reason for each.
3. Look the product up with `find_product_stock`. Check that it's in stock and use its real name and price. An item with a recipe holds no stock, so check its ingredients instead.
4. Write the caption: one clear idea, short, in the shop's words, with at most five hashtags. Never invent a price, an offer, an ingredient, an allergen claim or a customer quote.
5. Show the caption and change it until the user is happy.
6. On a yes, save it with `create_post_draft`, and pass on anything its checks report, such as a missing photo.

A draft isn't public. Publish or schedule (`publish_post`, `schedule_post`) only when the user asks for exactly that, after repeating which networks and when. Publishing usually waits for approval in SupplySynk.
