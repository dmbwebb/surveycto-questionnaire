# Google Sheets-backed forms: edit primitives, concurrency and tests

Home-grown reference for this skill. The read/write/upload workflow summary stays in `SKILL.md` ("Working with Google Sheets-backed forms"); this file holds the `gsheet_edit.py` primitives, the live-Sheet gotchas and the test suite. Read it before any multi-row edit on a live Sheet.

### Edit primitives in `gsheet_edit.py`

| Function | Purpose |
|---|---|
| `open_tab(doc_id, tab_title)` | Cache header layout + sheet_id for a tab |
| `find_row_by_value(tab, header, value)` | Find row number by `name` (or any column) |
| `get_cell` / `update_cell` | Single-cell read/write (USER_ENTERED parsing) |
| `update_cell_checked(tab, row, header, expected_old, new_value)` | Compare-and-swap: writes only if current value matches expected — best-effort guard against concurrent edits. Signature: `update_cell_checked(tab, row, header, expected_old, new_value)` (all positional, no kwargs). Returns `None` on success and raises `StaleDataError` if current value does not match expected. |
| `batch_update_cells(tab, edits)` | Write many cells in one API call; `edits` is `[(row, header, value), ...]`. No CAS — verify preconditions via a single bulk read. Retries on 429. |
| `bulk_set_column(tab, rows, header, value)` | One-call sugar over `batch_update_cells` for setting the same value across many rows of one column (the "disable a module" pattern). |
| `append_row(tab, row_dict)` | Append to bottom; returns landed row |
| `insert_row_at(tab, position, row_dict)` | Insert mid-tab, shifting rows down — preserves group structure |
| `delete_row(tab, row)` | Remove a row (rejects header row 1) |
| `rename_variable(tab, old, new)` | Rename in the `name` column AND every `${...}` reference in relevance/constraint/calculation/label/etc. — single-batch round-trip |
| `add_choice_list(doc_id, list_name, choices)` | Append a choice list; auto-detects whether the choices tab uses `name` or `value` (XLSForm allows either) |
| `set_text_color` / `get_text_color` | Foreground (text) color — for translation-status semantics |
| `add_cell_comment` / `add_translation_comment` | Fail-loud placeholders for true Google Sheets cell comments with @mentions. Public Google APIs cannot create UI-backed cell comments reliably; do not substitute notes or unanchored Drive comments. |
| `gsheet_io.get_drive_modified_time` / `get_drive_version` | Whole-file change sentinels (note: propagation can lag 30s+ — use `update_cell_checked` for tight loops) |

### Concurrency, rate limits, row shifts

When the user (or another concurrent agent) is editing the gsheet alongside you, three things bite:

- **Sheets API rate limit is 60 reads/min/user.** Per-cell `update_cell_checked` does ~2 calls per cell (one read, one write); 30+ cells in a tight loop will hit HTTP 429. Use `batch_update_cells(tab, edits)` (or the `bulk_set_column` shortcut) for bulk writes — one API call covers all rows, with built-in 429 retry. Read once via the exported xlsx (no API hit) to confirm preconditions, then batch-write.
- **Locating rows by `(name, type)` pair: never write per-row scanners that call `get_cell` in a loop.** A naive `find_row_by_nametype` that calls `get_cell(tab, r, 'name')` and `get_cell(tab, r, 'type')` for every row in a 1700-row form makes ~3400 API calls per lookup → instantly hits 429 or just hangs for many minutes. Instead: re-export the gsheet (`gsheet_io.exported_xlsx(doc_id)`), find target rows in the local xlsx with openpyxl (zero API calls), then build a single `batch_update_cells` write. Against the live Sheet, use the single `values.get` scan shown under the `find_row_by_value` bullet below.
- **Row numbers shift under you.** If you scan via `gsheet_io.exported_xlsx(doc_id)` and then write minutes later, a concurrent insertion above your target rows will shift everything down, and your row-number-keyed writes go to the wrong rows. The cell values *do* move with the content under insert/delete, so writes you already made stay correct — but verifications using stale row numbers will look broken even when the live state is fine. For risky write batches, prefer `find_row_by_value(tab, 'name', '<field_name>')` over hard-coded row numbers, and verify by name (not row) afterward.
- **Disabling a field requires updating its callers.** Before setting `disabled = yes`, grep the survey for `${field_name}` references in `relevance`, `constraint`, `calculation`, `label`, `choice_filter`, `repeat_count`, `required` (and the choices sheet). Either drop those refs or update the formulas — leaving them produces "field reference to non-existent field" errors at upload. Same applies to renames (already handled by `rename_variable`, but only it).
- **K2 forms with formula-based `name` cells (e.g. `="duration_"&B47`) trigger checker false-positive "blank/missing name" errors after an openpyxl save.** openpyxl writes formulas without cached values; the checker reads via pandas BEFORE the version-cell Excel recalc fires (recalc is the last check), so pandas sees these cells as NaN. To verify they're false positives, reload with `openpyxl.load_workbook(path, data_only=True)` AFTER running the checker — if the names resolve to real values like `duration_intro`, the form will upload fine. Common in K2 bracelet/lab/girls forms where `="duration_"&Bxx` appears at section ends. Don't try to "fix" the names; they're correct.
- **Disabling a whole module needs `disabled=yes` on EVERY row, not just the `begin group`.** A group-level relevance like `0=1` hides the questions on the device but the checker still treats the rows as active and flags duplicate names if you've added replacement questions elsewhere. Use `bulk_set_column(tab, rows, 'disabled', 'yes')` over the row range. Reads via the exported xlsx skip these rows correctly once disabled.
- **`find_row_by_value` returns the FIRST match, including disabled duplicates.** Survey forms commonly have an old disabled `pulldata` calculate at row ~150 and the active version at row ~400 with the same `name` AND same `type` (e.g. K2 endline mothers form has two `calculate id_exist` rows; three `note fin` rows). Filtering by `(name, type)` alone is therefore *not enough* — you also need to check `disabled`. Scan A:P (the disabled column is at index 15 in K2 forms) in a single `values.get` call and skip rows where `disabled.lower() == 'yes'`. That's also the rate-limit-friendly way to locate many anchors at once. Pattern:
  ```python
  svc = ge.sheets_service()
  res = svc.spreadsheets().values().get(
      spreadsheetId=tab.doc_id, range=f"'{tab.tab_title}'!A1:P"
  ).execute()
  values = res.get('values', [])
  for i, row in enumerate(values, start=1):
      if i == 1: continue  # header
      typ = row[0] if len(row) > 0 else ''
      nm  = row[1] if len(row) > 1 else ''
      disabled = row[15] if len(row) > 15 else ''
      if str(disabled).lower() == 'yes':
          continue
      # match (nm, typ) here
  ```
- **Inserting multiple rows at the same position: insert in REVERSE order to get the final order you want.** `insert_row_at(tab, 537, X)` followed by `insert_row_at(tab, 537, Y)` ends up with `Y` at row 537 and `X` at 538, because the second insert pushes the first one down. To land `[X, Y, Z]` at row 537+, call `insert_row_at(tab, 537, Z)`, then `Y`, then `X`. (Note: `insert_row_at` returns `None`; the landed row is the `position_row` arg you passed in.)
- **Appending choice rows may not land at the bottom of the visible choice list.** Google Sheets `values.append` appends to the API-detected data table, which can be shorter than the visible sheet if there are blank rows or separated blocks; `append_row()` can therefore land new choices near the top of `choices`. For choice-list additions that must stay adjacent to an existing list, prefer `insert_row_at()`/`moveDimension` near that list, then re-export and verify the final row order. A `values.update` to rows past the sheet's last grid row fails with `exceeds grid limits`; send an `appendDimension` request (rows, `length` = n) first.
- **Bulk row deletion (10+ rows): use `batchUpdate` with `deleteDimension` requests, bottom-up.** `delete_row` is single-row and will rate-limit on large jobs. For multiple contiguous ranges, send one `batchUpdate` with multiple `deleteDimension` requests, ordered bottom-to-top so earlier deletions don't shift later ranges. Pattern:
  ```python
  svc = gio.sheets_service()
  reqs = []
  for start, end in [(395, 427), (189, 219), (157, 187)]:  # bottom-up
      reqs.append({"deleteDimension": {"range": {
          "sheetId": tab.sheet_id, "dimension": "ROWS",
          "startIndex": start - 1, "endIndex": end,  # API is 0-indexed, half-open
      }}})
  svc.spreadsheets().batchUpdate(spreadsheetId=tab.doc_id, body={"requests": reqs}).execute()
  ```
- **Moving a contiguous block of rows: use `batchUpdate` with one `moveDimension` request.** `gsheet_edit.py` has no built-in "move rows" primitive, but the Sheets API does it atomically via `moveDimension`. Use this for module reorderings (e.g. shoving a contamination-prone module to the end of a 1500-row form) — far safer than read+insert_row_at-loop+delete_row, which is many API calls and risks partial state. Source range is 0-indexed half-open. `destinationIndex` is interpreted in the **original** (pre-move) coordinate space — it's the index *before which* the moved rows will appear, so to land moved rows just before original 1-indexed row `R`, pass `destinationIndex = R - 1`. Pattern:
  ```python
  svc = gio.sheets_service()
  req = {"requests": [{"moveDimension": {
      "source": {
          "sheetId": tab.sheet_id, "dimension": "ROWS",
          "startIndex": src_first - 1,  # 1-indexed → 0-indexed
          "endIndex": src_last,          # 1-indexed inclusive → 0-indexed exclusive
      },
      "destinationIndex": dest_row - 1,  # before original 1-indexed row dest_row
  }}]}
  svc.spreadsheets().batchUpdate(spreadsheetId=tab.doc_id, body=req).execute()
  ```
  After the move, total row count is unchanged and cells in the moved range follow their content (so any references to fields inside the moved block remain valid). `${...}` references work by name, not by row position, so XLSForm logic is unaffected by the reorder. ⚠️ **On a deployed form with data, only reorder within the same group nesting.** SurveyCTO tracks each field by its full path including enclosing groups — moving fields INTO or OUT OF a group/repeat, renaming a group, or changing repeat enclosure between versions breaks the linkage to already-collected data (exports treat it as a different field). Concretely, the wide CSV export then returns BLANK for every pre-move submission of those fields while the v2 wide JSON export still carries them (surveycto-data-analysis SKILL.md §Raw export gotchas has the backfill recipe) — so after any redeploy, diff non-missing counts per column between the old and new export before trusting the CSV. Whole-module moves that keep every field inside its original group are safe.
- **Dynamic choice lists referencing disabled roster fields produce 180+ "broken ref" errors even with no enabled consumer.** If a `pulldata`-style choice list (`list_hhmember`, etc.) has labels like `${hhmember1}` and the source `hhmember*` calculates are disabled, the checker flags every row in the choice list — even when the picker `select_one list_hhmember` is itself disabled. The choice list rows aren't auto-pruned. Fix: delete the dead choice-list rows outright (use the bulk-delete pattern above). **A single disabled roster can feed multiple choice lists.** AI Health pilot baseline had 5 lists (`household_members`, `companion_planning`, `household_members_hospital`, `household_members_decision`, `household_members_dm_select`) all referencing `${adult_label_1..15}` from the same disabled `adult_roster` repeat. After the first delete-and-recheck the checker still surfaced the others. Don't fix one and assume done — grep ALL cells in the choices sheet for `${<broken_ref>` patterns, find every `list_name` that hits, then bulk-delete in one pass.
- **Missing type-based conditional formatting in a gsheet export can be repaired from a healthy peer form.** If `surveycto_checker.py` reports missing `begin group`/`text`/`integer`/etc. rules on a Google Sheet-backed form, copy only the healthy survey tab's conditional-format rules whose formulas reference `$A1` or `$P1`, rewrite each range to the target survey sheet's `sheetId`/grid size, and add them with Sheets API `addConditionalFormatRule`. Then re-export and rerun the checker; this is a maintainability fix, not a SurveyCTO logic change.

### Translation status convention (K2)

K2 forms use an explicit `a_traduire` column in the survey/choices tabs to flag rows that still need Malagasy translation. **That is the canonical mechanism for this project.** Don't add red-text-on-Malagasy as a parallel channel — `a_traduire` is enough.

(The Hindi-style red-text rule documented elsewhere in this SKILL is for projects that don't have an `a_traduire` column. It still works mechanically — the `set_text_color` primitive is in place — but for K2 forms, prefer the column.)

### Google Sheets cell comments / @mentions

True Google Sheets cell comments with @mentions are **not currently automatable through the public Google APIs**. Existing UI-created comments appear through Drive `comments().list()` as anchored comments with `htmlContent` such as `@<a href="mailto:...">...</a>`, but Google documents that developer-defined Drive comment anchors are saved while Google Workspace editor apps treat them as unanchored. The Sheets API exposes cell `note`, not cell comments, and notes do not notify tagged users.

For that reason, `gsheet_edit.add_cell_comment(...)` and `add_translation_comment(...)` exist as fail-loud helpers: they validate the target shape and then raise `UnsupportedCellCommentsError` rather than creating a misleading note or file-level comment. The project default translation mention is `@<translator's Google account> traduction à vérifier stp` (the project's translation reviewer; the address comes from `$SURVEYCTO_TRANSLATION_ASSIGNEE_EMAIL`, empty by default, or the `assignee_email` argument).

### Tests

Live Google Sheets tests live in `tests/` and run against persistent Drive copies listed in local-only `tests/fixture_ids.json`. Start from `tests/fixture_ids.example.json`; the real fixture file is gitignored because it contains private Drive IDs. Each destructive test makes its own ephemeral copy and trashes it on exit, so fixtures themselves stay clean.

```bash
cd ~/.claude/skills/surveycto-questionnaire
cp tests/fixture_ids.example.json tests/fixture_ids.json  # then fill in real Drive IDs
PYTHONPATH=scripts ~/.venvs/mada-gsheet-tests/bin/pytest tests/ -v -c tests/pytest.ini
```

The `mada-gsheet-tests` venv exists only on some Macs; where it's missing, `PYTHONPATH=scripts ~/.venvs/lifecoach/bin/python3 -m pytest` works (has pytest + pandas + openpyxl).

The live-gsheet suite covers read flow, write flow, multi-tab edits, insert-at-position, concurrent-edit detection, delete, foreground color round-trip, batch writes, and fail-loud cell comment behavior. The `tests/test_checker_*.py` files (expression syntax incl. ODK-isms, impossible literals, public key) are offline — they need no fixtures and run on any Mac.
