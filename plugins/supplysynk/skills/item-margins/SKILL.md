---
name: item-margins
description: Show what items cost to make and what the shop earns on each. Use when the user asks about margins, profit per item, cost of a drink, cake or product, which items make the least money, or whether a price is right.
argument-hint: "[item]"
---

# Item margins

- **One item with a recipe:** find it with `find_product_stock` or `list_products`, then call `get_recipe` for its ingredients, cost, options and margin.
- **All items with a recipe:** call `recipe_costs`. It returns the lowest margin first.
- **Items bought and sold as they are:** use the cost and selling price from `get_product`.

Show item, price, cost, margin in money and margin in percent. Lead with the lowest margins, and say what drives the cost: usually one or two ingredients.

Be exact about gaps:

- Items listed under `missingCosts` look better than they are. Show them apart, with the ingredients that need a cost.
- These figures cover ingredients or purchase cost only, not wages, rent, waste or card fees.
- If no costs came back, the user's role can't see them. Say so and stop.

If the user asks "what if" about a price, work it out from the returned cost and show the sum. Change a price only when asked, with `update_product`. Price changes usually wait for approval in SupplySynk.
