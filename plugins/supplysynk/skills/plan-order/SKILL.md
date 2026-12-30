---
name: plan-order
description: Plan what to order from each supplier this week and, on a yes, draft the purchase orders. Use when the user asks what to order or reorder, wants a shopping list for suppliers, or says to restock.
argument-hint: "[supplier]"
---

# Plan this week's order

If the user named a supplier, plan for that one only.

1. If you haven't yet in this conversation, call `get_business_skill`. You need the suppliers' lead times and the owner's notes.
2. Call `get_reorder_suggestions`, and `list_purchase_orders` for what is already on its way.
3. Call `recall` for the suppliers and products involved, when that tool is available. Leave out or change anything the owner's notes rule out, and say why.
4. Show one table per supplier: item, left now, on the way, suggested quantity with its unit, and the cost if the tools returned one. Add the day to order by, counted back from the supplier's usual lead time.
5. List separately anything with no supplier set.

Then ask whether to draft the purchase orders. They need one place to deliver to: take it from `list_locations`, and ask which one if there are several. On a yes:

- for all the suggestions as they are, call `create_reorder_purchase_orders`;
- for a changed list, call `create_purchase_order` once per supplier with the agreed quantities, leaving `submit` out.

Drafts change no stock and aren't sent to anyone. Give the PO numbers, and say that sending them to the supplier is a separate step that the user decides. If a result says `pending_approval`, tell the user it's waiting under **AI approvals** in SupplySynk.
