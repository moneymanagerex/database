# PocketBase schema

`schema-import.json` is the canonical PocketBase collection baseline for MMEX
schema version 21. Its 25 business collections have the names and fields in
`../tables.sql`; `dbInfo` stores the MMEX schema version. PocketBase record IDs
are separate from the MMEX integer business keys. Matching field names does not
imply identical constraints, indexes, data semantics or synchronization.

Every collection additionally carries PocketBase's system `created` and
`updated` autodate fields, which are not part of the SQLite schema. PocketBase
stamps them on the server, so clients cannot forge them; they give the
Dashboard and future incremental synchronization a reliable server-side change
cursor. Only new or newly written records have values — records that predate
these fields keep empty timestamps and are never back-filled.

`defaults.json` contains the category and currency seed data used by the
WebApp. These files are bundled into the WebApp for remote initialization; in
the WebApp checkout run `sh scripts/sync-pocketbase-schema.sh` after changes,
and commit both repositories' changes together. Use `--check` to detect drift.
Run `node --test tests/pocketbase-schema.test.js` from the database root to
compare business collection names, fields and types with `tables.sql`
(requires Node.js and the SQLite CLI).

## Applying collection changes

PocketBase's `Required` option on a number field means non-zero, and on a text
field means non-empty. SQLite `NOT NULL` permits both zero and empty text. To
preserve MMEX values, the PocketBase baseline therefore leaves these fields
optional: `CHECKINGACCOUNT_V1.TRANSAMOUNT`,
`BILLSDEPOSITS_V1.TRANSAMOUNT`, `BUDGETTABLE_V1.AMOUNT`,
`STOCK_V1.PURCHASEPRICE`, `STOCK_V1.CURRENTPRICE`,
`STOCKHISTORY_V1.VALUE`, and `INFOTABLE_V1.INFOVALUE`. Optional PocketBase
number fields still default to numeric zero. For an existing instance, update
these field settings manually in the PocketBase Dashboard.

PocketMMEX does not change collection schemas: its signed-in user token is for
records, while collection updates require PocketBase superuser privileges.

Existing PocketBase v1 instances may be marked v21 by WebApp administrator setup
after a collection and field-type check. This is a schema-baseline transition,
not execution of SQLite's v20/v21 data repairs. Back up and stop other clients
before the transition; older WebApp versions reject v21.

Instances created from an earlier baseline that lacks `created`/`updated` are
repaired in place by the same setup run: it adds only those two system fields
to each collection, verifies the result, and leaves business data and the v21
version marker untouched. The repair is idempotent.

For each future MMEX schema version, review the corresponding SQLite changes
and provide a PocketBase-specific, ordered migration wherever needed. Preserve
record IDs and business data, validate preconditions and results, handle
partial failures, and advance the version only after success. Test upgrades
from all supported baselines on restored backups. Do not import a new snapshot
over an existing dataset as a substitute for migration.
