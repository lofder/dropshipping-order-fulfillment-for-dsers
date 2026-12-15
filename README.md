# Dropshipping Order Fulfillment & Tracking for DSers

Dropshipping order fulfillment and tracking with DSers: see which orders are waiting, fix what blocks them, and get them placed with AliExpress and other suppliers; then track orders and packages, sync tracking numbers to your store, and handle late, lost, and disputed deliveries.

Fulfilling dropshipping orders means checking every new order, fixing the ones a supplier will not take, placing and paying for supplier orders, then chasing tracking numbers and answering customers about late parcels. This plugin does that work in one Claude conversation, with your own DSers account:

- **Orders waiting**: how many orders need you, by status, across your stores.
- **Blocked orders**: why an order cannot be placed, such as a missing shipping method, an address the supplier rejects, or an item that is out of stock or has no supplier, with the fix and the choices you need to make.
- **Supplier orders**: the cost and profit of each order before it is placed. Claude places the orders you agree to; for AliExpress orders, Claude gives you a link to a DSers page with the selected orders, where you finish placing and paying. Payment links for orders awaiting payment.
- **Tracking**: where each parcel is, which ones are stuck, late, or returned, tracking numbers sent to your store, and the Shopify tracking email to the buyer.
- **Delivery problems**: late or lost parcels, wrong or damaged items, PayPal "item not received" disputes, and chargebacks, with official sources and messages for your customers.

DSers places orders only for store products linked to a supplier. Products you publish from DSers are linked already; link products added to your store another way in DSers Supplier Mapping first.

Before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat. Placing supplier orders spends your money, so Claude places only orders you have seen and agreed to.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and its skills are based on the order-fulfillment and package-tracking skills of the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skills**:

| Skill | What it helps with |
| --- | --- |
| order-fulfillment | Orders waiting by status, placement blockers and their fixes, placing supplier orders, payment links, items out of stock after the customer paid, cancelling eligible supplier orders |
| package-tracking | Parcel status and events, stuck and returned parcels, tracking numbers in the store, the Shopify tracking email, delivery problems and disputes |

The DSers connection also gives Claude the DSers tools for the rest of a dropship store's daily work, such as product research, listings, pricing, and supplier mapping. This plugin adds skills only for orders and deliveries.

## Try it

- "Review my awaiting-order items, explain the placement blockers, and show which supplier orders are ready for my approval."
- "Show packages with delivery exceptions, inspect their tracking details, and prepare a refresh for the packages I select. Show any proposed Shopify buyer notification before sending."
- "Why can't order 1052 go through?"
- "A customer opened a PayPal dispute saying they never received order 1048, but I think it was delivered. What do I do?"

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Dropshipping Order Fulfillment & Tracking for DSers, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**

```text
/plugin install dropshipping-order-fulfillment-for-dsers --marketplace lofder/dropshipping-order-fulfillment-for-dsers
```

On Claude Code versions before 2.1.275, add the marketplace first:

```text
/plugin marketplace add lofder/dropshipping-order-fulfillment-for-dsers
/plugin install dropshipping-order-fulfillment-for-dsers@dropshipping-order-fulfillment-for-dsers
```

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_order_fulfillment&utm_content=readme)
- A DSers Advanced, Pro, or Enterprise plan. These plans include MCP Connection; Basic does not ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)).
- At least one Shopify or Wix store connected in DSers.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains two skills and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-order-fulfillment-for-dsers@0.1.5`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The DSers connection gives Claude all DSers tools, including write operations such as placing supplier orders, changing prices, and publishing listings. The skills in this plugin can change an order's address, notes, shipping method, or the supplier product for one of its items; place supplier orders; create payment links; cancel eligible supplier orders; refresh supplier and tracking details; send or replace tracking numbers in your store; and ask Shopify to email a buyer. Claude shows each change first and makes it only after you agree in the chat. Placed orders are real supplier orders; a payment link charges nothing until you pay on its checkout page. Claude's own tool permission prompts still apply.
- Messages to customers and replies to disputes are drafted for you to send. The only message the plugin can trigger is the Shopify tracking email, after you agree.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-order-fulfillment-for-dsers@dropshipping-order-fulfillment-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-order-fulfillment-for-dsers/issues)

## License

[MIT](LICENSE)
