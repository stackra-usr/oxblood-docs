# Architecture

Fully server-driven. No product apps.

## Model

```text
┌──────────────────────────────────────────────────────┐
│  Backend (Blood)                                    │
│                                                     │
│  • Business logic   (rules, queries, actions)       │
│  • UI definition    (pages, views, routes,          │
│                      components, state, validation)  │
│  • Returns a UI schema on every request             │
└──────────────────────────────────────────────────────┘
                           │ UI schema
         ┌─────────────────┬────────────────┐
         ▼                 ▼                 ▼
   Web renderer     Desktop renderer   Mobile renderer
   (tiny host)      (tiny host)        (tiny host)
```

## Folder layout

```text
packages/                  # everything product-related
  commerce/
    quote.rule.ts
    quote.query.ts
    quote.page.ts          # UI lives here
    quote.action.ts

hosts/                     # generic renderers only
  web/
  desktop/
  mobile/

oxblood.config.ts
```

`hosts/` never contains product code. Adding a screen means adding a file under `packages/`.

## What you write

```ts
export const QuotePage = define.page({
  owner: "commerce",
  route: "/quote",
  intent: "Let the user change quantity and see the total.",

  view(state: QuoteState): View {
    return view("column", [
      view("quantity-input", { bind: "quantity" }),
      view("text", { text: formatCents(state.total) }),
      view("button", {
        label: "Checkout",
        action: "checkout",
        disabled: !state.canCheckout,
      }),
    ]);
  },
});
```

## What the client receives

```json
{
  "route": "/quote",
  "state": { "quantity": 2, "total": 4100 },
  "tree": [
    { "type": "quantity-input", "bind": "quantity" },
    { "type": "text", "text": "$41.00" },
    { "type": "button", "label": "Checkout", "action": "checkout" }
  ]
}
```

The renderer has a component map and nothing else.
