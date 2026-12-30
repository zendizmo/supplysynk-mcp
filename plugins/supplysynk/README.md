# SupplySynk for Claude

![SupplySynk](logo.png)

Run your shop from a conversation. Ask Claude what's running low, plan this
week's order, see what each item earns, use stock before it expires, and draft
a post. Claude works with your real SupplySynk account, and you decide how much
it may change.

You need a [SupplySynk](https://www.supplysynk.com) account with a business.

## Install

In Claude Code, type these one at a time:

```
/plugin marketplace add zendizmo/supplysynk-mcp
/plugin install supplysynk@supplysynk
```

## Connect your shop

1. Type `/mcp`, choose the SupplySynk server and choose to authenticate.
2. Your browser opens SupplySynk. Sign in as you always do.
3. If you belong to more than one business, pick one.
4. Choose what Claude can do (below) and press **Allow**.

Claude Code runs on your own computer, so the page says that access goes to an
app on this device. That is expected if you started the connection yourself.

## Try it

- "What's running low?"
- "Plan this week's order from my milk supplier."
- "Which drinks make us the least money?"
- "What should we use before it expires?"
- "Draft a post about the mango tea."

Or start a job by name:

| Type | What it does |
|---|---|
| `/supplysynk:my-business` | Answer anything about your shop |
| `/supplysynk:running-low` | What's out, what's low, what's on the way |
| `/supplysynk:plan-order` | What to order from whom, then draft purchase orders |
| `/supplysynk:item-margins` | What items cost and what you earn on each |
| `/supplysynk:use-first` | What expires soon and how to use it |
| `/supplysynk:draft-post` | A post with your real product and price |
| `/supplysynk:connection-help` | Sign in, switch shop, permissions, disconnect |

## Claude knows your shop

Once you sign in, Claude reads a description of your own business from your
account: what you sell and make, your suppliers and how long they take, your
busy days, and the notes you asked it to keep. Only people signed in to your
business can read it. This plugin is the same for everyone and contains no
business's data. See and edit yours in SupplySynk under **Settings →
Assistant**.

## You stay in charge

| Choice | What happens |
|---|---|
| **Look only** | Claude reads your stock, orders and reports. It changes nothing. |
| **Ask me first** | Every change waits for you in **AI approvals**. |
| **Everyday changes** | Routine changes, such as a stock correction or a draft purchase order, happen straight away. Big ones still wait: prices, sending a purchase order, publishing a post, deleting things. |

Claude can never do more than your own role in SupplySynk. Everything it does is
in your activity log under your name. Change the choice at any time in
**Settings → Connected apps and AI**.

## Two shops

Each sign-in covers one business. To switch, clear the sign-in in `/mcp` and
sign in again. To keep a second one connected too, copy its address from
**Settings → Connected apps and AI** and run:

```
claude mcp add --transport http second-shop https://www.supplysynk.com/api/mcp/your-second-business
```

## Disconnect

In SupplySynk, open **Settings → Connected apps and AI** and press
**Disconnect**. Access stops straight away, and anything still waiting for
approval is turned down. Then remove the plugin with
`/plugin uninstall supplysynk@supplysynk`.

## If something doesn't work

| What you see | What to do |
|---|---|
| Claude says it has no SupplySynk tools | Type `/mcp` and sign in to the SupplySynk server. |
| The wrong business | Clear the sign-in in `/mcp`, sign in again and press **change** on the approval page. |
| "Look only, so it can't make changes" | Change the choice in **Settings → Connected apps and AI**. |
| A change didn't happen | It may be waiting. Open **AI approvals** in SupplySynk. |
| No costs or margins | Your role can't see costs. Ask the owner. |
| "Needs authentication" in `/mcp` | The sign-in ran out, or someone pressed **Disconnect** in SupplySynk. Sign in again. |

Anything else: [contact us](https://www.supplysynk.com/contact).

## Data

The plugin is text files and a web address. It runs no code on your computer.
When Claude uses SupplySynk, it sends your request's details (for example a
product name or an order quantity) to `www.supplysynk.com` and gets your
business's data back. That data becomes part of your conversation with Claude.
You sign in on SupplySynk's own page; the plugin never sees your password.
[Privacy policy](https://www.supplysynk.com/policy) ·
[Terms](https://www.supplysynk.com/terms)
