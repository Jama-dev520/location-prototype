# Location Management Admin Console — Product Requirements Document

**Version 8.9.1 ｜ 2026-12-10 ｜ Status: draft for review**

Companion files: clickable prototype (`index.html`), Duplicate check v3.0 (rule document), field mapping (v5.1.0, pending update to this model).

---

## 1. What changed, and why

Version 5.x split the work across three pages: a vendor list, an OC list, and a separate duplicate-check page. In practice the operator did not work that way. Every decision started from a provider record and ended on the same record, and the split forced three navigations to answer one question.

Version 6.0.0 collapses the console into **one list**. Sync state, the whitelist switch, the duplicate decision and the OC location id all live on the row they belong to.

| | v5.1.0 | v6.0.0 |
|---|---|---|
| Pages | Vendor list, OC list, Duplicate Check | **one record list** (+ a Duplicate Check page for pairs, 8.5.0) |
| Store identity | a second id (`OC-…`) held on a separate record | **the vendor location id itself**; duplicates linked by a marker |
| Change awareness | implied by drift badges on the OC page | explicit **New / Changed** marker against the last snapshot |
| Pushing to eBay | values flowed downstream on their own | **going live is the publish**; no separate apply step |
| Duplicate decision | a dedicated page with a queue | select two rows, **Mark as duplicate** |
| Whitelist | per-store sign-off on the OC page | **Enable switch on the row**, plus batch add/remove |
| Filters | three text conditions plus facets | adds **Zipcode**, **Enable**, **Change**, **Duplicates** |

The rule document (Duplicate check v3.0) still governs how similarity is computed. This PRD governs what the operator sees and does. Where the two disagree about identity, this document wins: the prototype is the contract for this release.

---

## 2. Scope

### 2.1 In scope

- One list of every vendor location the providers send, with its sync state, its Enable state and its duplicate marker.
- Change detection against the previous sync snapshot, at field level.
- Applying new or changed records to eBay, one at a time or in bulk.
- Putting records on the whitelist (going live) and taking them off, one at a time or in bulk.
- Marking two records as one store, which produces the OC location id both of them carry.
- Filtering, sorting and exporting the list.
- A record profile that shows what changed and the history of it.

### 2.2 Out of scope for this release

- Editing provider values. The console does not correct addresses; it flags them, and the provider fixes the source.
- Automatic duplicate detection. Similarity may be shown as a hint, but a person makes the call.
- Automatic go-live. A record never enters the whitelist by itself.
- Multi-store batching by region or campaign. Bulk operations operate on selected rows only.
- Permissions beyond the two existing roles (Operations / Viewer).

---

## 3. The model in one page

```
Provider sync (23:30, one batch)
        |
        v
+------------------------------------------------+
|  vendor_location                               |
|  id            <- the only identity            |
|  name, address, city, state, zip               |
|  source, sweeper, qr_dropoff, status           |
|  live, blocked                                 |
|  duplicate_of  (points at the record it dups)  |
|  sync_state (new | changed | synced)           |
|  sync_fields, last_synced_at                   |
+------------------------------------------------+
```

Three facts drive every behaviour in this document.

1. **The vendor location id is the identity.** There is no second key. A record is a store; when two records turn out to be the same store, one carries `duplicate_of` pointing at the other, and both keep their ids.
2. **A store has one live record.** Of the two records in a duplicate pair, exactly one may be live at a time; putting one live takes the other off.
3. **A changed record is not live.** When the provider moves a value, the record leaves the whitelist until somebody puts it back. Nothing stale reaches a customer.

---

## 4. Data model

### 4.1 vendor_location

| Field | Type | Notes |
|---|---|---|
| `id` | varchar | `LOC-xxxxx`, assigned at intake, never rewritten. The downstream key |
| `name`, `address_line1`, `address_line2`, `city`, `state`, `postal_code` | varchar | as delivered; never edited here |
| `source` | enum | `PUDOpoint (PUDO)` / `packagehub (LMS)` / `M&MP` |
| `sweeper` | enum | who actually collects; `PUDO Inc` / `LMS` |
| `status` | enum | `active` / `inactive` / `removed`, from the provider |
| `qr_dropoff` | boolean | provider capability: the counter scans a customer code |
| `live` | boolean | on the whitelist; being live is how a value reaches eBay |
| `blocked` | boolean | read-only here; set by the platform |
| `list_removed_reason` | enum NULL | `UNSIGNED` / `PENDING_CHANGE` / `DUPLICATE_SWITCHED` / `PROVIDER_DISABLED` / `RECORD_VOIDED` |
| `duplicate_of` | varchar NULL | the record this one duplicates; `NULL` for the primary |
| `sync_state` | enum | `new` / `changed` / `synced` |
| `sync_fields` | json NULL | which fields moved, for the Changed marker |
| `last_synced_at` | timestamp | when eBay last accepted this record |

### 4.2 What is *not* in the model

**There is no `oc_location` table.** Version 8.0.0 removed it, and with it the `OC-{ST2}-{City3}-{Zip5}-{seq6}` id. The table existed to give a store one identity while several source records fed it; once a record *is* the store, that identity was a second name for the same row, and every rule about it (minting, never rewriting, retiring on merge) was bookkeeping for a duplicate key.

Consequences worth naming: no mint sequence, no "OC Location ID" filter, no store profile separate from the record, and downstream joins on `vendor_location.id` directly.

### 4.3 Invariants

| # | Invariant | Enforced by |
|---|---|---|
| I1 | A duplicate keeps its own id and never adopts its primary's | the decision writes `duplicate_of` only |
| I2 | At most one record of a duplicate pair is live | going live unlists its counterpart |
| I3 | `blocked` is never written by this console | no write path exists |
| I4 | A record with `sync_state != synced` is not live | changed records are taken off the list on ingest |
| I5 | An id is never rewritten once issued | minting is append-only |
| I6 | A record whose provider status is not `active` is never live | the switch is disabled, the API refuses, batch add skips |

---

## 5. Sync and change detection

### 5.1 Snapshot

Every run stores the full provider payload before it is applied. The next run diffs against that snapshot, not against the last value we happened to keep on the row.

```
run N:   snapshot_N = provider payload
         diff(N, N-1) -> per record: new | changed(fields) | unchanged
run N+1: snapshot_{N+1} = provider payload
         diff(N+1, N) -> ...
```

### 5.2 Classification

| Condition | `sync_state` | On the list |
|---|---|---|
| The record did not exist in the previous snapshot | `new` | `New` badge under the id |
| The record exists and at least one compared field differs | `changed` | `Changed` badge; the differences are listed in the profile |
| The record exists and nothing compared differs | `synced` | no badge |

Compared fields: `name`, `address_line1`, `address_line2`, `city`, `state`, `postal_code`, `phone`, `opening_hours`, `services`, `sweeper`, `status`. Coordinates are stored and shown but do not produce a change signal of their own.

### 5.3 The consequence: a changed record leaves the list

When a record is classified `changed` or `new` and it is currently supplying a store, the store is taken down as part of ingest:

```
vendor_location.live = false
log PENDING_CHANGE_OFFLINE(vendor_id)
log WHITELIST_REMOVED(vendor_id, reason = PENDING_CHANGE)
```

The id is not touched. The store is simply not live until a person acts. This is the one place where the console refuses to be helpful: a customer must never receive a value the operator has not seen.

---

## 6. The list

### 6.1 Columns

| # | Column | Content |
|---|---|---|
| 1 | Select | checkbox for batch actions |
| 2 | **Vendor Location ID** | id, clickable to the profile; `New` or `Changed` badge underneath when applicable |
| 3 | Name | provider name |
| 4 | Address | line 1, line 2 in a lighter tone |
| 5 | City / Province | `Brooklyn, NY` |
| 6 | Zip | first five digits |
| 7 | Source | `PUDOpoint (PUDO)` etc. |
| 8 | Sweeper | badge, or `missing` |
| 9 | **QR** | `QR` badge when the source supports QR drop-off, `—` when it does not |
| 10 | Status | provider status badge |
| 11 | Enable | switch on every row, reading `Enable` / `Disable`; `Blocked` badge when the platform blocks the store |
| 12 | Duplicate | `duplicate of LOC-xxxxx` on the duplicate, `—` on a primary |
| 13 | Issues | count of open issues, clickable |
| 14 | Updated | provider timestamp |

QR drop-off is a **provider capability**, not a note: the customer receives a code and the counter scans it. It sits beside Sweeper because both are facts about how the store operates, and it is read from the feed — the console never guesses it, and a dash means the source does not offer it.

### 6.2 Badges, not a column

There is no Sync column. A record that matches eBay carries no badge at all; only the ones that moved are marked. A list where every row shouts is a list nobody scans.

### 6.3 Ordering

Rows are grouped by pair: a store and its duplicate sit on adjacent lines, primary first. Within a group the order is stable. Outside a group, the provider order is preserved.

When a Zipcode filter is active and more than one row matches, the rows are ranked by **the duplicate check's own score against one anchor**, before grouping. The anchor is the **oldest record in the result set** — earliest `created`, tie-broken by id. The score is the duplicate check's score — Address Line 1 only, out of 100 (8.0) — printed on every other row; the anchor carries an `anchor` chip in place of a number.

Using the duplicate score rather than a bespoke one is the point: *"why is this row first?"* has to have the same answer on the list and in the pair dialog. Since the score ignores zip, every row in the lookup is ranked on its street line alone — which is the evidence a person reads anyway. Name similarity breaks ties, then the id, so the order is total and stable.

The anchor is deliberately not "the first row". A base that depends on the current sort re-ranks the whole list whenever another filter changes, which reads as if the data moved. The oldest record is fixed, and it is also the row every later record could be a duplicate of. Grouping happens after ranking, so a **marked** duplicate still sits next to its primary.

### 6.4 Pagination

The list is paged at **20 rows** by default (50 and 100 selectable in the pager). Three rules:

- **Paging comes after ranking.** Ordering is a property of the whole result, so the sort runs first and the page slices the sorted list — page 2 of a zip lookup is the next twenty *by score*, not an arbitrary twenty.
- **The count is about the result, never the page.** The toolbar reads `33 vendor location(s) · page 1 of 2`, the pager reads `Showing 1–20 of 33`, and **Export CSV writes every filtered row**, not the visible page.
- **A selection outlives the page it was made on.** Ticks live in a set, not in the DOM; changing pages, changing the page size or coming back from a profile keeps them. The batch bar says so (`2 selected · 1 on other pages`), because a count whose rows you cannot see is a count you have to be told about. `Select all` means **all on this page** — selecting rows nobody has looked at is not a selection.

Any filter change returns to page 1.

### 6.5 Empty state

A filter combination with no matches says so and offers a Reset. It does not silently show the full list.

---

## 7. Enable and the whitelist

### 7.1 The switch

| Row state | Rendered |
|---|---|
| `status` is `inactive` or `removed` | disabled `Disable` switch: the store is not operating, so it cannot be released to eBay |
| `blocked` | red `Blocked` badge, not clickable |
| `live = true` | green capsule `Enable` |
| `live = false` | grey capsule `Disable` |

Clicking a capsule toggles the store. The operation requires the Operations role.

There is nothing to mint first: a record always has its id, so the switch is a single write on the row.

### 7.2 One source per store

The two records of a duplicate pair can never both be live. They hold different ids now, so the rule cannot come from the id — it is enforced on the pair. Turning one on turns the other off in the same click:

```
live(record A) = true
if the pair's other record is live:
    live(record B) = false, list_removed_reason(B) = DUPLICATE_SWITCHED
    log DUPLICATE_UNLISTED(B.id, reason = DUPLICATE_SWITCHED)
    log WHITELIST_REMOVED(B, reason = DUPLICATE_SWITCHED)
```

`LIVE_SOURCE_CHANGED` is gone with the concept of a store that can switch supplier: a record either supplies the store or does not.

Turning off the record that is currently live takes the **store** down.

### 7.3 Going live applies the values

A record whose `sync_state` is not `synced` cannot be live (I4). Going live therefore does two things at once: it writes the current values to eBay and flips the switch.

```
if sync_state != synced:
    sync_state = synced
    log CHANGE_APPLIED(vendor_id, previous_state, synced)
live = true
```

This is deliberate. There is no separate "confirm" step; confirming without publishing would leave a record marked clean while eBay still holds something else.

### 7.4 Batch

Selecting rows reveals a batch bar: `Add to whitelist & apply`, `Remove from whitelist`, `Mark as duplicate`, `Clear selection`.

Batch add follows the same rules per row: an id is minted when missing, the switch flips, the values are applied, and a row that cannot go live is skipped and counted. The result toast reports processed and skipped counts.

---

## 8. Duplicate handling

### 8.0 The score

A pair is scored on **one field**: Address Line 1, out of 100. Before comparing, the unit is cut away (`STE / SUITE / UNIT / APT / BLDG / FL / RM` or `#` and everything after it), then the line splits into a house number and a street — 50 points each:

| Half | Points | Rule |
|---|---|---|
| House number | 50 | identical → 1.0; same street and within 10 doors → 0.85; same street but further → 0.4; different street → 0 |
| Street | 50 | Dice over adjacent character pairs |

Zip, province, city and **name** are not in the score. Geography is the *scope* — which records are compared and which tab you are looking at — and inside one zip it is a constant, so scoring it handed every pair 50 free points and filled MEDIUM with neighbours. `POSTAL ANNEX` is a franchise and a store can be rebranded; a name is not evidence of a location.

Labels: **≥ 80 HIGH**, **50–79 MEDIUM**, below that LOW. LOW means *compared, not alike* — never "not compared". The full rule, with the measurements behind it, is `Deplicate-check v3.2` §6.2.

### 8.1 The decision

A store may arrive as **two records or three or four**. The decision is the same shape at every size: pick **one record to keep**, and every other record in the group points at it.

| Group size | Where it starts | The dialog |
|---|---|---|
| 2 | two selected rows, or a pair row on the suspected board | both records side by side (id, name, address, city, zip) + the score as **reference only** |
| 3+ | the cluster card on the suspected board, or 3 rows selected in the table | a **picker**: one row per record (id, name, address, live state), radio to keep one |

- **Keep as the store** is the only control — a radio, defaulting to the record that is live, else the one with the earliest `created`, else the lowest id.
- There is no id to choose, type or merge: `duplicate_of` **is** the decision, and every record keeps its own id.

**Keeping a record also enables it.** The keeper is the record eBay receives, so the same confirmation enables it and publishes its current values. Without that, keeping the non-live record of a pair would take the store off eBay at the exact moment a person decided which record represents it. The dialog states the outcome for whichever record is selected, and the gate is the same one the switch uses: a record the provider reports `inactive`, or one blocked in the database, is **not** enabled — the dialog says so and the store stays off.

### 8.2 Outcomes

| Situation | Result |
|---|---|
| Group of 2 | the other record gets `duplicate_of = kept.id` |
| Group of 3+ | **every** other record gets `duplicate_of = kept.id` — a star, never a chain |
| A dropped record is live | it is unlisted, because only one record of a store may supply eBay |
| The kept record was itself a duplicate | that old link is cleared first, so the keeper becomes the root of its group |
| The keeper is not enabled | it is enabled by the same confirmation, publishing its current values; if the gate refuses (inactive / blocked), it stays off and the dialog has already said so |
| Re-marking an already-marked group | the direction is refreshed; no id ever changes |

`duplicate_of` always points at the **keeper**, never at another duplicate. That is a rule, not a preference: "who is the store" has to be one hop away, because ordering, the `Duplicate` column, live exclusivity and the export all read it. A chain would make each of them walk.

After confirmation each dropped record is written to `duplicate_pair` with status `merged`. **No id is rewritten, merged or retired** — the operation writes a relationship, not an identity.

### 8.3 What a duplicate is not

A duplicate is a **record**, not a store. It keeps its own values, its own issues and its own history. It can be the live source if the operator prefers it (section 7.2) — going live on any member takes every other member off, not just the one the dialog named. It cannot exist without a primary, and it can never be a keeper.

### 8.4 Filtering duplicates

| Value | Returns |
|---|---|
| `Duplicated records` | both sides of every group, keeper first, members adjacent |
| `Suspected duplicates` | not a value any more; unmarked pairs belong to the Duplicate Check page (10.1) |
| `No duplicate` | the rest |

The filter reads the relationship, not the id.

### 8.5 Unmarking

A marker that can only be set is a one-way door. The `duplicate of` badge carries a small `×`; the keeper carries none, because there is nothing to undo on the primary.

- It clears `duplicate_of` and changes nothing else: the id, the values and the **Enable state** stay exactly as they were, on both records. Unmarking is a statement about identity, not about visibility — a link corrected by hand must never take a store off eBay.
- The pair is kept as `unmerged` and logged as `DUPLICATE_UNMARKED`. Nothing is deleted.
- The pair returns to Duplicate Check as a suggestion, with the same score, so it can be decided again.
- In a group of three, unmarking one member takes only that member out; the keeper and the remaining duplicates still point at it.

---

## 9. How a value reaches eBay

There is one path: **going live**. A record's values are written to eBay when the record is put on the whitelist, and at no other time.

That is the whole publish model. It also answers the question the old screen asked with a button: if a store is not live, eBay has no reason to hold its values; if it is live and the provider moved a field, it was taken off the list on ingest, and putting it back publishes the new value.

Two ways to go live, same effect per row:

| Action | Writes values to eBay | Flips live |
|---|---|---|
| Clicking `Enable` on a row | yes, for that record | yes |
| `Add to whitelist & apply` (batch, after filtering) | yes, for each selected record | yes |

The described flow is therefore: filter `Change = New` or `Changed`, select the rows, `Add to whitelist & apply`. Nothing else is needed, and there is nothing to reconcile afterwards.

An earlier draft carried `Apply to eBay` and, before that, `Push differences`. Both were second paths to the same effect, and both allowed a record to be marked clean while eBay still held the previous value. A single path cannot drift from itself.

---

## 10. Filters

All filters are multi-select with type-to-find. Values within one filter are OR; filters combine with AND. Selected values are shown as chips; Reset clears every control, including the ones added in this release.

| Filter | Values | Notes |
|---|---|---|
| **Vendor Location ID** | up to 20 conditions, space or comma separated | substring; any match |
| Name | up to 20 conditions | a condition is a phrase, all words required |
| Province | facet | counts reflect the other filters |
| City | facet | cascades from Province |
| Zipcode | up to 20 conditions | first five digits; a multi-row result is ranked by the duplicate score against the oldest record, and that score is printed on the row |
| Source | facet | three values |
| Status | facet | provider status |
| Enable | facet | `Enable` / `Disable` / `Blocked by system` |
| Change | facet | `New` / `Changed` / `No change` |
| Duplicates | facet | `Duplicated records` / `No duplicate` — the pair queue lives on the Duplicate Check page (10.1) |
| Sweeper | facet | `PUDO Inc` / `LMS` |
| Issues | facet | has open issue / none |

### 10.1 Duplicate Check is its own page (8.5.0)

A **marked** duplicate is a fact about a record — the row says `duplicate of`, and the record list is the right place for it. A **suspected** one is a fact about a *pair*, and one record can sit in several. Keeping the queue inside the record list meant the list carried two different objects at once, so it moved out: **Duplicate Check** is a page under Quality, and the record list's `Duplicates` filter is back to `Duplicated records` / `No duplicate`.

The page asks three questions and nothing else:

| Filter | Values | Notes |
|---|---|---|
| Province | facet | counts are records, not pairs |
| City | facet | cascades from Province |
| Duplicate level | `HIGH` / `MEDIUM` | `LOW` is not a duplicate by definition and never appears |

The result is scoped in three steps, in the same order as the operator's question:

| Step | Shown | Why |
|---|---|---|
| No city chosen | one card per city: `Brooklyn · 2 zips · 12 pairs` | the city is the smallest unit an operator owns, and it keeps the next screen short |
| City chosen | one tab per zip that **has** a pair, with the count; no tab for an empty zip | the zip is the neighbourhood a person can actually read; a tab that leads nowhere is a dead end |
| Zip chosen | one card per group of three or more, then the plain pairs, HIGH first; MEDIUM collapsed behind one summary line | a pair is the decision unit, so it gets a row — and when three records are all HIGH against each other, three rows would pretend to be three decisions instead of one |

Rules:

- The pair list is computed from the page's own filters. The city list, the zip tabs and the level counts are all derived from the same result, so a tab can never open onto nothing.
- Pairs where either record is already marked are excluded — a confirmed decision leaves the page and lives in the `Duplicate` column of the record list.
- Confirming a pair or a group runs the flow in section 8: one keeper, everyone else points at it, the keeper is enabled.
- When a city has no pair left, the page says so (`No pair left in this city`) and suggests picking another — it never shows an empty tab.
- The score is the duplicate check's score, the same number the pair dialog prints.
- A **cluster card** holds three or more records connected by HIGH pairs. It names the members, the number of pairs inside it and the strongest score, and offers one action — `These N are one store`. MEDIUM links never create a cluster: a MEDIUM is the same street with a different door number, which is usually a different building, and chaining those would turn a block into one store.

---

## 11. Record profile

Clicking a Location ID opens the profile. One page and four tabs, each labelled with its phase:

| Tab | Phase | What it is |
|---|---|---|
| Basic Info | 1 | the store, its operating facts and its record — three groups on one page |
| Operation Hours | 1 | the week, one row per day, with today's state |
| Issues | 1 | what is wrong with this record |
| Change History | 2 | every change ever recorded on it |

**A phase-1 tab can still contain a phase-2 element.** The `changed` badge on a field — and the `was …` line under it — is a *diff against the last snapshot*, not a reading of the record. That comparison loop (baseline, diff, the `Change` column, closing an issue when the value arrives) ships in phase 2, so the badge carries the P2 stamp even though the tab around it is phase 1. With the phase tags switched off, the profile looks like a plain record.

The same split runs through the issue ledger: **flagging an issue is phase 1** — it is the one thing a person may do to provider data (the console never edits a value), and without it the Data Issues page could only show what a machine can see. **Closing an issue automatically when the next sync delivers a valid value is phase 2**, because it depends on the same comparison.

### 11.1 Basic Info

Three groups, in the order a person checks a store:

| Group | Rows |
|---|---|
| **Store** | name, phone, address (line 1 and line 2), postal code, city and province, coordinates |
| **Operations** | sweeper, cutoff time, time zone, services, QR drop-off |
| **Record** | source, status, created, updated |

**Operations is not a tab any more.** Five rows behind a click is a click for nothing, and it left the basic tab half empty, as if a store had nothing to say about itself. They are one page because they are two halves of the same question.

Two details in that group:

- **The time zone shows its offset and the local clock**: `America/New_York  UTC-05:00  5:33 am local`. A zone name does not say what time it is, and the offset is not a constant — it moves twice a year. Both are derived from the zone at render time, never stored.
- **The cutoff time is local time**, printed as a time (`3:00 pm`), not as `15:00` out of the database.

### 11.2 Operation Hours

One row per weekday, Monday first, in the order a person checks a week, with the door's state in the header:

```
MON  5:30 am to 11:00 pm
TUE  5:30 am to 11:00 pm
...
SUN  6:00 am to 10:00 pm
```

- **12-hour time** (`9:00 am to 7:00 pm`), because that is how the provider states it and how a customer reads a door sign. `midnight` replaces `23:59`, which is a feed convention rather than a time.
- **Today is tinted**, and the header answers the first question anyone has — *is it open now*: `open now · closes 11:00 pm`, or `closed now · opens today at 5:30 am`, computed in the store's own timezone. `open all day` for a locker.
- **`Closed`** for a day the provider did not give. `Open 24 hours` for a day open around the clock.
- Two ranges in one day stay two ranges, joined with a comma — a lunch closure is not a data error.
- Feeds send hours as `["MONDAY","09:00","17:00"]` or as `{day, timeRanges}`. Both are folded into one shape at load, and a day that arrives twice is merged — a weekday can never print twice.
- When no structured hours arrive, the tab says **`No opening hours from this provider.`** instead of seven `Closed` rows, and shows the provider's free text underneath when there is any. Seven `Closed` rows would be a claim the data does not make.
- A day open for less than three hours keeps its warning: that is a truncated feed, not a rota.
- **Services moved out of this tab** and live in the Operations group of Basic Info. Hours and services are not the same question and were only sharing a tab for want of a better place.

The demo data follows the same rule: a newsstand opens at 5:30 am, a postal annex shuts at 7 pm and not on Sunday, one store takes a lunch break, a locker never closes, and each store carries the zone of its own city rather than one default zone copied across the fixture.

### 11.3 Field-level change (phase 2)

In Basic Info, a field that moved since the last snapshot carries a `changed` badge, the P2 stamp and the previous value:

```
Phone          8443008533  [changed] [P2]
               was 8443008500
```

Only fields that actually changed are marked. A profile with nothing changed looks like a normal profile.

### 11.4 Change history (phase 2)

The history tab lists every entry for the record, newest first, including one row per changed field from the sync run:

| Time | Type | Field | Old | New |
|---|---|---|---|---|
| 2026-11-25 02:14 | PROVIDER_SYNC | addr1 | 2908 Avenue I | 2918 Avenue I |
| 2026-11-25 02:14 | PROVIDER_SYNC | postal | 11210-2214 | 11210 |

Operator actions appear in the same timeline: enable changes, duplicate decisions, unmarks.

---

## 12. State machine

Two independent dimensions, which is why a single status column was a mistake.

**Sync state**

```
new ──────────(go live)─────────> synced
 │                                   │
 │                          (provider moves a field)
 │                                   v
 └────────(provider moves)──────> changed ──(go live)──> synced
```

**Live state**

```
not live ──(switch on, sync_state = synced)──> live
    ^                                            │
    │                              (provider moves a field)
    └──────────── live = false ──────────────────┘
```

`blocked` sits outside both: it is a platform state, readable and not writable here. A blocked store cannot be switched on, and the attempt is refused rather than silently failing.

---

## 13. API surface (draft)

| Method | Path | Purpose |
|---|---|---|
| GET | `/vendor-locations` | list with filters, paging, sort |
| GET | `/vendor-locations/{id}` | profile, including `sync_fields` and previous values |
| POST | `/vendor-locations/{id}/live` | `{ live: true }` — applies the current values, flips the switch |
| POST | `/vendor-locations/live` | bulk, `{ ids, live }` |
| POST | `/duplicates` | `{ a, b, keep }` — write `duplicate_of`, unlist the dropped record if it was live |
| GET | `/duplicates/{id}` | pair detail |
| GET | `/change-log?loc_id=` | history for one record |

Errors worth designing for: switching a blocked store, going live on an `inactive` record, and marking a pair that would leave two live records for one store.

---

## 14. Acceptance criteria

1. The sidebar contains exactly one business page. No store list, no duplicate page, and no OC id anywhere in the interface.
2. A record that is new or changed shows a badge under its id. A synced record shows nothing in that position.
3. A changed record is not live after ingest, and the whitelist shows it as removed with reason `PENDING_CHANGE`.
4. Clicking the badge-bearing id opens a profile where the moved fields are marked `changed` and show the previous value.
5. The Change History tab lists one `PROVIDER_SYNC` row per moved field, newest first.
6. Clicking `Enable` on a record with `sync_state = changed` publishes the current values and clears the badge in one action.
7. Two records of a pair cannot both be live. Turning one on unlists the other and logs `DUPLICATE_UNLISTED`.
8. A blocked store renders a badge, not a switch.
9. There is no `Apply to eBay` button: filtering `Change = New`, selecting the rows and pressing `Add to whitelist & apply` writes the values, clears the badges and puts the stores live in one action.
10. Selecting two records and confirming `Mark as duplicate` writes `duplicate_of` on the dropped one; neither id changes, and nothing is minted.
11. The duplicate row shows `duplicate of LOC-xxxxx`; the primary shows `—`. Both rows still show their own vendor location id.
12. The `Duplicates` filter returns the pair together, adjacent, primary first.
13. A Zipcode lookup returns every record of that zip, ranked by the duplicate-check score against the oldest record in the result; the score is printed on each other row and the anchor is labelled. The same number appears in `Mark as duplicate` for that pair. Narrowing the same zip with another filter changes neither the anchor nor the relative order.
14. Reset clears the text fields, all nine facets and the zip condition; the row count returns to the full list.
14b. The list pages at 20 rows by default (50 / 100 selectable). The pager states `Showing 1–20 of 33`, the toolbar adds `page 1 of 2`, a filter change returns to page 1, ticks survive page changes and the batch bar reports how many sit on other pages, and Export writes every filtered row rather than the visible page.
15. Either record of a pair can be made live; doing so unlists the other one and logs `DUPLICATE_UNLISTED`.
16. Batch add skips rows that cannot go live and reports how many were skipped.
17. Export writes one row per vendor record with its id, live state and duplicate marker.
18. Every row carries a live switch, including records with no id; clicking one mints the id and puts the store live in a single action.
20. A record whose provider status is `inactive` (or `removed`) renders a disabled switch, cannot be switched live by any path, and mints no id.
21. The QR column sits beside Sweeper and shows `QR` only where the source offers drop-off; elsewhere a dash.
19. The id column and the id filter are both labelled `Vendor Location ID`; no bare "Location ID" survives in the interface.
20. No `OC-…` id appears in the list, the filters, the profile, the export or the API. Release history is the only place the old id is still named.
21. `Duplicate Check` is a page of its own, filtered by Province, City and Duplicate level. With no city selected it lists cities that have pairs; with a city it lists one tab per zip that has a pair, and no tab otherwise; `LOW` never appears.
22. The board lists unmarked pairs only, HIGH before MEDIUM, each with both ids, the score and one `Mark as duplicate`; confirming a pair removes it from the board and writes `duplicate_of`.
23. Three or more records connected by HIGH pairs appear as **one cluster card** with N members and one action; the action opens a picker listing every member, and confirming writes `duplicate_of = keeper` on all the others — never on another duplicate.
24. Going live on any member of a group unlists every other member, and each unlist is logged with its own id.
25. Confirming `Mark as duplicate` enables the keeper in the same action — including when the live record was the duplicate, so the store never goes dark. A keeper the provider reports `inactive`, or one blocked in the database, is not enabled, and the dialog states that before the click.
26. `duplicate of` carries an unmark control; confirming it clears the pointer, leaves both records' ids, values and Enable states untouched, logs `DUPLICATE_UNMARKED`, and the pair returns to Duplicate Check.
27. The score is Address Line 1 alone: unit numbers are stripped before comparing, name/zip/city/province change nothing, and the same street with a different door number scores lower than the same door.
28. Clicking a vendor location id opens that record's profile. The tab strip carries phases: **Basic Info, Operation Hours, Issues = P1; Change History = P2**. A field-level `changed` badge inside a P1 tab also carries P2, because it is a diff against the last snapshot.
29. Operation Hours prints exactly seven rows, Monday first, as `MON 5:30 am to 11:00 pm` / `SUN Closed` / `Open 24 hours`; today's row is tinted and the header states whether the door is open now; no weekday appears twice; a record with no structured hours says so instead of showing seven `Closed` rows.
30. Basic Info carries the operating facts (sweeper, cutoff, zone, services, QR) as a group rather than a separate tab, and the zone row shows the current UTC offset and the local clock — a store in California reports a Pacific offset.
31. A day-level hours issue names the day in prose — `Opening hours · Saturday` — with the judgement in the type badge (`Missing` / `Incorrect`). A `Missing` day carries no reason line; a short day states only what was read — `Saturday reads 10:00-12:00 — two hours` — with no comparison to the rest of the week.

---

## 15. Open questions

| # | Question | Owner |
|---|---|---|
| 1 | When a changed record is taken off the list, should the store go down immediately or at the end of the sync window? | Operations |
| 2 | Should going live on a changed record require an explicit confirmation of the diff, rather than doing both in one click? | Product |
| 3 | When a store's two records sit in different zips, each id follows its own record's zip — is that the intent, or should the pair share one? | Product / Data |
| 4 | How long should a retired id keep resolving, for downstream orders that still reference it? | Downstream contract |
| 5 | Should the duplicate marker be reversible without a merge, i.e. can a pair be un-marked? | Operations |
| 6 | Do we need a bulk duplicate action (many pairs at once), or is two-at-a-time enough? | Operations |

---

## 16. Migration from 5.x

| Step | Action |
|---|---|
| 1 | Copy `live` and `blocked` from `oc_location` onto the record that supplied it (`live_source`), then drop the table |
| 2 | Backfill `duplicate_of` from the old shared-id groups: every member except the live one points at the record that kept the group |
| 3 | Leave `vendor_location.id` untouched — it is now the only key, and downstream joins on it |
| 4 | Tell downstream once: `MC_LEGACY_OC_ID(vendor_id, legacy_oc_id)` for every record that used to answer to an `OC-…` id, so they can re-key without guessing |
| 5 | Retire the `/oc-locations` endpoints after the last consumer confirms |

---

*End of document. Version 8.9.1, 2026-12-10.*
