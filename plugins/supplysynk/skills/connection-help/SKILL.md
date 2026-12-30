---
name: connection-help
description: Help connect Claude to SupplySynk, sign in, switch business, change what Claude may do, or disconnect. Use when SupplySynk tools are missing, sign-in fails, a change is refused, or the user asks about permissions or their other shop.
---

# Connect to SupplySynk

Give only the steps that fit the problem. The user signs in themselves: never ask for a password, code, key or token.

**Sign in (Claude Code):** type `/mcp`, choose the SupplySynk server (`plugin:supplysynk:shop`), choose to authenticate, then sign in to SupplySynk in the browser. Pick the business if asked, choose what Claude can do, and press **Allow**. In a terminal, `claude mcp login plugin:supplysynk:shop` does the same.

**Sign in (claude.ai or the Claude app):** open the plugin's page and connect SupplySynk under **Connectors**.

**What Claude can do**, chosen when connecting:

- **Look only:** reads, changes nothing.
- **Ask me first:** every change waits for approval in SupplySynk.
- **Everyday changes:** routine changes happen straight away; big ones, such as prices or sending a purchase order, still wait.

Change it in SupplySynk under **Settings → Connected apps and AI**. Claude can never do more than the user's own role.

**Another business:** each sign-in covers one business. To switch, clear the sign-in in `/mcp` and sign in again. If the wrong business is shown, press **change** on the approval page. To keep two connected at once, add the second with its own address from **Settings → Connected apps and AI**:

`claude mcp add --transport http second-shop https://www.supplysynk.com/api/mcp/<business>`

**A tool is missing or refused:** the access level, a permission that was unticked, or the user's role doesn't allow it. Connect again to add a permission, or ask the business's owner about the role.

**"Needs authentication" after it used to work:** the sign-in ran out, or someone pressed **Disconnect** in SupplySynk. Sign in again.

**Disconnect:** press **Disconnect** in **Settings → Connected apps and AI**. That cuts access off at once and turns down anything still waiting. Removing the plugin alone doesn't do that.

Still stuck: https://www.supplysynk.com/contact
