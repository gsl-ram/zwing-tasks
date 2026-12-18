# zwing-console-spa — PR #807

### zwing-console-spa — reviewed at `00d649bff`

Run: lint ✅ · prettier ✅ · specs 907/907 (83 files) · build ✅ (8 GB heap) · browser yes (local SPA, "Store Session-001")

Reviewer note: the fix and its test were written by Claude in the same session, so this is not an
independent review.

| # | Label | File:line | Finding | Evidence | Suggestion | Status |
|---|---|---|---|---|---|---|
| 1 | Should fix | PR description | Template left as is: placeholder text under "Description", every checkbox empty | PR body | Delete the placeholder, tick "Bug fix" and what was tested, add the repro steps | Fixed (2026-12-17) |
| 2 | Nit | `tests/views/Packets/CreatePacket.spec.js:3-7, 21-29` | Source is imported through `../../../src/...`; AGENTS.md asks for the `@/` alias, in `vi.mock` too | 64 spec files use `@/`; this is the only one with a relative `src` path | Use `@/...`; tried on a temporary copy, the test passes | Fixed (`e3010d9e6`) |
| 3 | Nit | `tests/views/Packets/CreatePacket.spec.js:19` | `onBeforeRouteLeave` is mocked but not needed | The test passes without it | Remove the line | Fixed (`e3010d9e6`) |
| 4 | Should fix (follow-up, not for this PR) | `GRN/CreateGrn.vue:33`, `StockAdjustment/ManageAdjustment.vue:31`, `OpeningStock/ManageOpeningStock.vue:36` | Same leak: the accordion field is keyed on the header store and calls its API from Goods Transfer | Browser: GRN calls `/console/advice/list`; the other two call `/console/stockpoints/allocated/699` | One shared accordion wrapper that unmounts its slot, instead of a flag in each page | Open |
| 5 | Nit (Gemini) | `tests/views/Packets/CreatePacket.spec.js:39` | Stores are shared between tests and not reset in `beforeEach` | Only one test today, so nothing breaks; the suggested `pinia.state.value = {}` keeps old values and makes `$patch` throw | `selection.$reset()` and `packetStore.$reset()` | Open |

`StockpointTransfer/ManageTransfer.vue` has the same pattern, but the create page did not leak in the browser.
