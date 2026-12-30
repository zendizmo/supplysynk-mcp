---
name: use-first
description: Show which stock expires soon and how to use it up. Use when the user asks what expires, what to use first, what's going off, or how to cut waste.
argument-hint: "[days]"
---

# Use it before it expires

Look 7 days ahead unless the user gave another number.

1. Call `list_inventory_lots` with `expiringWithinDays`. It includes lots that have already expired.
2. Show **Already expired** first, then the rest, soonest first: item, lot, quantity with its unit, location and date.
3. For ingredients, call `recipe_costs` and `get_recipe` to find items that use them, and say roughly how many of an item the lot would make (lot quantity divided by the amount in the recipe).
4. Suggest one or two ways to sell or use the largest amounts, such as featuring an item. Offer to draft a post.

Only products tracked by lot appear here. If nothing comes back, say that expiry dates may not be recorded, not that nothing expires.

Never say that expired food is fine to use. If the user threw something away, offer to record it with `adjust_inventory`, giving the reason and the lot it came from, after they confirm the item, quantity and location.
