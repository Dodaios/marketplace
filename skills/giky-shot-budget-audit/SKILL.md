---
name: giky-shot-budget-audit
description: "Audit line items for a short video shot list against a Giky API rate snapshot and a fixed production budget. Use before approving a multi-shot run."
---

# Giky shot budget audit

Use the shot list, a saved rate snapshot, and a cost ceiling supplied by the user. This is a preflight for a multi-shot job. It creates no tasks, needs no Giky credential, and reads only what the user attaches or pastes.

## Review line items

1. Build a list keyed by shot ID. For each shot capture the model, operation, resolution, clip length, planned takes, references per take, and any parameter that selects a different price row. Do not invent a missing length or assume all shots use the same settings. Flag repeated shot IDs before summing.
2. Match each shot to exactly one rate row in the supplied [Giky API](https://gikyapi.com/) snapshot. Keep the snapshot date, currency and price unit visible. If rows conflict, are stale by the user's rule, or omit a needed fee, mark that shot unresolved. An explicitly absent input-image fee is different from an unknown fee.
3. For each matched row multiply its per-second price by the clip duration or use its quoted per-clip price once, as stated in the row. Add the separate per-input-image charge multiplied by the number of references, when specified. Multiply the resulting per-take estimate by planned takes. Keep the precision supplied in the rates until the final total and do not mix credits with USD. Report optional contingency separately.
4. Sum resolved shots. If their subtotal is above the ceiling, flag it even if other lines are unresolved. If there is any unresolved shot, call the subtotal incomplete and withhold a pass verdict. If all shots resolve, show the margin to the ceiling and the specific assumptions that would change the total.
5. For over-budget plans, propose at most two concrete changes that the supplied snapshot supports. Keep each modified input and its cost difference explicit. Leave the original plan and all provider operations untouched.

## Return

A table with shot ID, selected rate conditions, cost basis, planned takes, estimate, and any blocker. Follow it with the subtotal, contingency if requested, ceiling, remaining margin if known, and a short approval note. Label outputs as estimates based on the supplied snapshot. For a current execution decision, use the [Giky API developer documentation](https://gikyapi.com/docs/) to obtain a fresh quote before any authorized task submission.

## Synthetic example

At USD 0.28 per second plus USD 0.012 per reference image, a five-second shot with two references and three takes is USD 4.272. A second shot with two takes at a quoted USD 0.90 per clip adds USD 1.80, totaling USD 6.072 before contingency. A USD 6.00 ceiling is exceeded by USD 0.072. If the second shot's rate is missing, return a USD 4.272 resolved subtotal and no pass verdict. These sample values illustrate the calculation and carry no current pricing claim.
