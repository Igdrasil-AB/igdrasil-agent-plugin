# Igdrasil Bokföring

The Igdrasil Bokföring plugin connects Claude, ChatGPT/Codex and Grok to
[Igdrasil](https://igdrasil.se), the Swedish BAS accounting platform from
Igdrasil AB. You can ask about your company's results, VAT position, open
invoices, documents and bank reconciliation.

This repository holds the plugin manifest, the pointer to the hosted MCP server
and three skills: monthly finance review, Swedish VAT review and open invoice
review. It contains no product code.

## What it can do

When you connect the hosted Igdrasil MCP server, your AI client can:

- Read headline figures, the resultaträkning (income statement), the balance
  sheet, the VAT position (rutor, amount to pay or reclaim), open customer
  invoices, accounting documents, bank balances and the reconciliation status.
- Prepare changes as staged operations: journal entries and corrections, bank
  matches, supplier payments, VAT returns, employer declarations and more. A
  staged operation changes nothing in your books until it is approved.
- Complete three kinds of change after you confirm them in the chat: posting a
  voucher, reconciling bank lines, and recording a supplier payment against a
  bank payment that already happened. The assistant shows you the exact change
  first, and nothing happens until you say yes. Your connection also needs
  write access, and the company must allow writes from AI clients. Period
  locks and the usual accounting checks still apply.

## What it cannot do

AI clients connected through this plugin cannot move money or pay invoices
from your bank, file VAT or tax returns, or change booked entries. They cannot
approve staged operations other than the three changes above. Those go through
the [Igdrasil app](https://accounting.igdrasil.se), and payments and filings
must also be signed by a person. The server enforces this, not the assistant.

If you connected before December 2026 with read access only, reconnect and
allow write access to use the confirmed changes.

## Hosted MCP server

```text
https://accounting.igdrasil.se/api/mcp
```

Sign-in is OAuth, and your AI client handles it. The package carries no secret
of any kind, and none is needed.

ChatGPT and Codex use `https://accounting.igdrasil.se/api/mcp/chatgpt`. It
lists every operation as its own tool and leaves out the search-and-call
router, which OpenAI's plugin review does not accept. Sign-in and permissions
are the same on both. The OpenAI package lives on the
[`openai-package`](https://github.com/Igdrasil-AB/igdrasil-agent-plugin/tree/openai-package)
branch.

Developer documentation: <https://developer.igdrasil.se/mcp-api>

## Security

If you find a way through this plugin to change the books without the
person confirming that exact change, or to move money or file a return
without a person approving and signing it in the Igdrasil app, that is a
defect in Igdrasil. Please email [erik@igdrasil.se](mailto:erik@igdrasil.se)
and do not open a public issue with customer data in it.

## Legal

- Privacy policy: <https://igdrasil.se/privacy>
- Terms: <https://igdrasil.se/terms>
- Licence for this package: Apache License 2.0. The Igdrasil product is
  licensed separately.

## Contact

Support: [erik@igdrasil.se](mailto:erik@igdrasil.se)
