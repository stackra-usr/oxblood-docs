# Authoring grammar

One shape for every primitive. Plain TypeScript. No decorators. No required classes.

## Form

```ts
import { define, ok, type I32, type Result } from "@oxblood/core";

export const ShippingRule = define.rule({
  owner: "commerce",
  status: "stable",
  intent: "Free shipping at or above the threshold; otherwise the flat fee.",

  run(subtotalCents: I32, threshold: I32, fee: I32): Result<I32, never> {
    return ok((subtotalCents >= threshold ? 0 : fee) as I32);
  },
});
```

```ts
export const QuoteQuery = define.query({
  owner: "commerce",
  status: "stable",
  intent: "Cart total: quantity × unit price − voucher + shipping.",
  route: "/v1/quote/{quantity}/{voucherCents}",

  handle(quantity: I32, voucherCents: I32, threshold: I32, fee: I32): Result<I32, never> {
    const net = Math.max(0, quantity * unitPriceCents - voucherCents) as I32;
    const shipping = ShippingRule.run(net, threshold, fee);
    return shipping.ok ? ok((net + shipping.value) as I32) : shipping;
  },
});
```

## Surface

```ts
define.rule({ ... run() })
define.query({ ... handle() })
define.action({ ... effects, handle() })
define.job({ ... schedule, run() })
define.workflow({ ... steps() })
define.listener({ ... on, handle() })
define.page({ ... view() })
define.view({ ... })
define.schema({ ... })
define.policy({ ... check() })
```

## Rules

1. Metadata is data (`owner`, `status`, `intent`, `route`, `effects`).
2. One function per declaration (`run` or `handle`).
3. Always return `Result<T, E>`.
4. Use branded numbers (`I32`, `I64`, `F64`). No raw `number`.
5. Effects are declared, never discovered.

## Why this form

- Human-readable: looks like normal TypeScript.
- AI-native: one regular shape. Agents rarely invent invalid structure.
- Lowerable: direct map to Blood functions, `Result`, and `needs` clauses.
