# Developer experience

## Authoring loop

1. Write a TypeScript file using `define.xxx`.
2. Save.
3. Instant feedback:
   - Type errors
   - Oxblood diagnostics (unsupported feature, missing intent, undeclared effects)
   - Live preview of the result or UI schema
4. Run the same code from the terminal (`pnpm test`, `pnpm check`).
5. `pnpm build:targets` emits Blood + native/WASM. Generated files are never hand-edited.

## What the developer sees

| Moment | Experience |
|--------|------------|
| Writing | Autocomplete on `define.`. Required fields enforced by types. |
| Save | Diagnostics point at the exact source line. |
| Playground | Change a value → result updates. Same code that lowers. |
| Terminal | `pnpm test:quote` runs the reference runtime in <1s. |
| Build | Produces Blood source + WASM/native. Digests and sample inputs are verified. |
| Error | Clear message + link to the rule that was violated. |

## AI-native properties

- One shape. Agents do not invent variants.
- Intent is required.
- `Result` is mandatory.
- Effects are declared fields.
- Small surface that fits in one context window.

## Reference runtime first

Node/Vitest executes the TypeScript so you can iterate without Blood installed. Blood lowering is a second step that must produce identical results.
