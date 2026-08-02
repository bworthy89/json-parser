# Transaction Amount Finder

A single-page tool for cash device event JSON. It reads the payloads, totals every
transaction, and tells you which files contain a given amount.

Not a CLI — open `index.html` in any browser and use it. There is no install step, no
build, and no server. Files are read locally by the browser and nothing is uploaded.

## Using it

1. Open `index.html` (double-click it, or drag it into a browser tab).
2. Point it at your data — **Choose folder…** scans a whole directory tree,
   **Choose files…** takes individual files, or drag a folder anywhere onto the page.
3. Leave the amount blank to list every transaction with its total, or type an amount
   to find it.

The summary strip answers the question directly: how many transactions match, and how
many of your files contain the amount. Click any row to see the denomination breakdown,
the event's identifiers, and cassette content/movement totals. **Copy CSV** and
**Download CSV** export whatever is currently listed.

## How an amount is calculated

A transaction's amount is the sum of `Amount` across the event's `DenomDetails` entries.
For the sample deposit that is:

| Denom   | Value      | Count | Amount  |
| ------- | ---------- | ----: | ------: |
| $100.00 | `00010000` |     2 | $200.00 |
| $50.00  | `00005000` |     1 |  $50.00 |
| $20.00  | `00002000` |     9 | $180.00 |
| $10.00  | `00001000` |    13 | $130.00 |
| $5.00   | `00000500` |    18 |  $90.00 |
| $1.00   | `00000100` |    23 |  $23.00 |
| **Total** |          | **66** | **$673.00** |

`Value` is in minor units, so `00002000` is a $20 note. Every line is cross-checked
against `Value × Count`; when the stated `Amount` disagrees the row is flagged **check**
rather than silently corrected, and the expanded view shows what the arithmetic implies.
The same flag appears when cassette movement does not reconcile with the deposit detail.

## Match scope

By default only the **transaction total** is compared, which is what "was this deposit
$673.00?" means. Two further scopes can be switched on:

- **Denomination line** — matches a single line within a transaction, e.g. the $90.00 of
  fives in the sample.
- **Cassette content / movement** — matches per-cassette totals and their individual
  lines, for tracing where the money physically sat or moved.

A **± tolerance** widens every comparison; leave it empty for exact matching. Comparison
is done in integer cents, so floating-point representation never causes a near miss.

## What it accepts

- A payload object, as in `samples/glory-20480427-1890.json`.
- A file holding an array of payloads — a day's export becomes one row per transaction.
- A payload whose `EventList` holds several events — again, one row each.
- Events are located by structure rather than by a fixed path, so extra nesting or
  renamed wrappers still parse.

Files that are not valid JSON, or that contain no events, are counted and listed under
"could not be read" instead of failing the whole scan.

## Repository layout

```
index.html   the tool — self-contained, no dependencies
samples/     five example files covering deposits, dispenses, a multi-event
             payload, an array export, and a file with a deliberate mismatch
```

The samples total $4,370.00 across 7 transactions; searching `673.00` matches 2 of them
in 2 different files.
