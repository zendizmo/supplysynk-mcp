---
name: running-low
description: Show what the shop is running low on or out of. Use when the user asks what's low, what's out of stock, what they're about to run out of, or whether they have enough for the week or weekend.
---

# What's running low

1. If you haven't yet in this conversation, call `get_business_skill` for background on the shop.
2. Call `get_attention_items` for what is out or at its reorder point, and `get_reorder_suggestions` for quantities, incoming stock and the usual supplier.
3. Sort into **Out now**, **Low, nothing on the way** and **Low, but on order**.
4. For each item give what's left with its unit, its reorder point, and the supplier. For ingredients, name up to three items that need it when you know them from `get_recipe`.
5. Compare with the supplier's usual lead time. Mark anything likely to run out before a new order could arrive, and say what that is based on.

Also say:

- how many products have no reorder point (`withoutReorderPoint`), because they can't show up here. Items made from a recipe are in that count too and don't need one: their ingredients do;
- the date of the latest sale, if sales come from uploaded files, because anything sold since isn't counted.

Change nothing. Finish by offering to plan the order.
