---
name: bulk-edit-from-spreadsheet
description: Apply a CSV of price changes, delists or sold marks to existing Secnd stock. Always previews first (an edit proposal for prices, a dry run for delists and sold marks), shows the diff, and applies only after the seller confirms. Use when the seller has a sheet of SKUs or product ids with changes.
---

# Bulk edit from a spreadsheet

Read `skills/secnd-connector/SKILL.md` first if you have not this session.

The seller's explicit instructions outrank the defaults here, including the 100-row cap and how the plan is presented. The one step to keep is the preview and the seller's confirmation before anything is applied, because price changes, delists and sold marks reach live listings and the server requires it anyway.

## 1. Read the sheet

Columns, case-insensitive. One of `product_id` or `sku` is required per row.

| Column | Meaning |
|---|---|
| `product_id` | Secnd product id (UUID) |
| `sku` | resolved to a product id with `get_marketplace_listings` (`skus`, one call for the whole sheet) |
| `new_price` | number, store currency |
| `action` | `delist`, `sold`, or empty |
| `marketplaces` | for a price: only send it to these marketplaces; for `delist`: only end these. Split on `;` or `,` |
| `sale_source`, `sale_price` | for `sold`: where it sold and for how much |

Rows whose SKU does not resolve go in an "unmatched" list for the seller. Cap one run at 100 rows.

## 2. Preview everything

Group rows by what they do. Nothing reaches a marketplace in this step:

- Price rows: `edit_listings` with `listings: [{ productId, changes: [{ field: "price", value: <new_price> }] }]`, up to 12 listings per call; split a longer sheet into several calls. Add `marketplaces` to a listing only when its row names them; without it the price goes to every marketplace where the listing is live. Each call returns a proposal (`proposalId`, one `changeId` per price, the saved and the new value) and shows the seller a card.
- Delist rows: `delist_listings` with `productIds` and optional `marketplaces`, `dryRun` left at its default (true).
- Sold rows: `mark_sold` with `productIds`, `saleSource` and `salePrices`, `dryRun` left at its default (true).

Show the seller the plan: current vs new price and the % change (point out any drop over 50%), which live listings would end, and every warning or refused value the tools return (a product with no live listing, a marketplace that needs reconnecting). Rows refused with `AGENT_ACTION_NOT_ALLOWED` or `AGENT_DAILY_CAP_REACHED` are listed with `error.fix`; the seller changes that at https://www.secnd.ca/agents.

## 3. Apply only after an explicit yes

- Prices: the seller presses Apply on each card, where they can also untick marketplaces. If they approve in chat instead, call `apply_listing_edits` with the `proposalId`, the `changeIds` they approved and a new `idempotencyKey`. Apply saves in Secnd and sends each price to the listing's marketplaces. Then call `get_listing_edits` with the `proposalId` until no marketplace result is `sending`.
- Delists and sold marks: repeat the same calls with `dryRun: false` and the `planToken` from the dry run. A `planToken` lasts 10 minutes and only fits the arguments of its dry run: if the seller removes rows or the token expires, dry-run again. Then poll `get_delist_results` with `waitSeconds: 25` until nothing is `pending`.

## 4. Report

Per row: done, failed with `error.fix`, or skipped. A failure with `needsComputer` must be done by the seller on a computer; give the link. Never re-apply a failed row on your own.
