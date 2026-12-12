Records come into a **profile** (one person's health records). Only the profile's owners and editors can add,
correct or undo records; viewers can't.

Sanguity is in beta. **Keep your original exports**: Sanguity shouldn't be your only copy. Before a large import,
take a backup (an admin's **Settings → Install → Backups → Back up now**, or
`docker compose exec app python -m server.manage backup`; see [[Backups and Restore]]).

## What you can bring in

| From | What to upload |
|---|---|
| Epic MyChart | The "download my record" export |
| CareSpace / OncoEMR | The portal's export |
| Most other portals | A C-CDA health summary (XML), or FHIR R4 (bundles, or Blue Button / patient-access NDJSON) |
| iPhone (Apple Health) | The whole export zip (Export All Health Data), including the Health app's Health Records from hospitals and clinics |
| Insurers | UnitedHealthcare's or Blue Cross Blue Shield's `claims.json`, any insurer's EOB spreadsheet (CSV), or Blue Button (FHIR) claims |
| Labs | A lab results spreadsheet (CSV); Quest or Labcorp lab report PDFs (**Experimental**, see below) |
| Payments for care | A spreadsheet (CSV) you download yourself from a bank, card, HSA provider or budgeting app: a date, who was paid and the amount (and what it was paid with, and a memo, where it has them). Sanguity doesn't connect to banks, cards or HSA accounts |
| Another Sanguity | A profile's **Export everything** zip |

Watch, sleep and scale readings come from your phone instead: see [[Phone and Watch]].

## Upload an export

To upload, choose **Add → Upload files** (on every page; or **Sources → Upload files**), then pick or drop:

- a zip as you downloaded it (no need to unzip it; a phone can upload it as it is),
- a folder you've unpacked, or
- single files.

You can also drop files anywhere on a signed-in page. The upload starts as soon as the files are chosen, and
one card follows it from Sending to Saved. A file named `.zip` that isn't a zip says so.

From an iPhone: in the Health app, tap your picture, then **Export All Health Data**, and upload the zip it makes.

The files go to your Sanguity server only, and are kept there encrypted as the import's original files. They're in
**Export everything** and in backups, and go when the profile is deleted.

## Review before saving

Sanguity recognises the format itself and shows a review. **Nothing is saved until you press the button at the
foot of the review.** The review shows:

- the format and the dates it covers ("C-CDA health summary (XML) · Jan 15, 2025 – Jun 10, 2026"),
- what's new, by kind of record, with a few examples of each,
- what's already in the profile, and what's possibly the same as a record from another source,
- lab names Sanguity doesn't know, to match to a series of yours or keep separate (your choice is used for later
  imports from that source),
- notes on anything it left out (a row whose date can't be read, a document with no date).

The button says what it does ("Add 6 lab results"). To stop instead, cancel: nothing is saved, and the upload is
removed. An import you leave half-reviewed waits under **Sources → Overview → Waiting for you**.

## Duplicates

- Records the profile already has are **skipped unless you tick them**. An allergy, problem or appointment already in
  its lists isn't added twice.
- A lab result with the same test, time and value as one another source brought is offered as **possibly the same**.
  Tick it to show the two as one result; nothing is merged unless you tick it. A result shown once lists both
  sources, and you can undo the link later from the result's panel.
- Uploading the same file twice: the second review says it's all already there.
- A lab draw you add anyway from **Already here** is saved with its text results too.

## Undo an import

Each upload is saved as one import. To undo it:

- right after saving, choose **Undo…** in the message that says what was imported, or
- later, open **Sources → Import history** and choose **Undo this import…** on it.

Undoing removes the records, files and watch data that import brought, and nothing else. The import stays in the
history, marked as undone, and you can upload the same files again.

## Type records in

For records on paper, or from a portal with no export, open **Add → Type records in** (or **Sources → Type records
in**).

- Lab results go one per row, as in a spreadsheet: the date, the test, its value and unit, and the reference range
  printed beside it. You can paste rows copied from a spreadsheet.
- Everything else is a button under **Add a record**, which adds its form below the ones before: visits, hospital
  stays, procedures, imaging and reports, medications and pharmacy fills, problems, immunizations, insurance claims,
  out-of-pocket payments (with a receipt), upcoming appointments, vitals taken at a visit, home readings (blood
  pressure, glucose, temperature, blood oxygen, weight, steps), workouts, and letters or documents with a PDF or
  picture attached.
- Each entry is checked as you type. One the profile already has is left out unless you tick **Save again what's
  already there**.
- **Save** stores everything as one import, which you can undo from the import history like any other.

A height goes in the profile's page, **About → About this person**, with its history.

## Correct a record

Portals get things wrong: an outpatient scan coded as a hospital stay, a visit on the wrong day, the same
appointment twice. To fix one, click it on the Timeline and, in its panel, choose:

- **Hide**
- **Rename**
- **Fix date**
- **Not a hospital stay** (for stays)
- **Merge with…** another event within a week. The open event keeps its own title, date and details and gains the
  ones it was missing. A lab draw merges only with another lab draw, and a lab result only with another lab result.

An edited event says **Edited**, with what changed and who changed it; owners and editors can undo it there. **All
edits** in the panel lists every edit. Corrections belong to the profile, not to an import: undoing an import or
importing the same records again keeps them, and they apply again to the same events.

## Experimental ways in

These work but have had the least use. Don't rely on them as your main way in.

- **Experimental: Quest and Labcorp lab report PDFs.** Upload them like any file. Check each value against the PDF
  before adding.
- **Experimental: SMART Health Links and Cards** (**Add → Paste a Health Link (experimental)**). Few providers issue
  them yet. Sanguity first shows what the link says; fetching it contacts its host, and only when you choose **Fetch
  and preview**. What's fetched is reviewed like an upload.
- **Experimental: connected sources** (signing in to a patient portal or health plan so records come in on a
  schedule). They're hidden: nothing of them is shown and nobody is contacted for them, and an install that had them on
  keeps them. Only the command line turns them on, and they're not recommended yet. The README no longer describes
  them; [docs/connected-sources.md](https://github.com/sanguity/sanguity/blob/main/docs/connected-sources.md) does.

## Large uploads

An admin sets the limits under **Settings → Install → General → Uploads and Health Links** (each applies after a
restart). By default one file can be up to 4096 MB and one upload up to 16384 MB unpacked.

While an import is read, a decrypted copy sits in the app container's memory-backed `/tmp`, so it needs room for the
largest upload (an Apple Health export unpacks to several times its zip). On TrueNAS, raise **Memory** under
Resources for a large one. An upload that won't fit is refused, saying how much it needs, before anything is
decrypted.

## If your export doesn't import

Open an issue on [GitHub Issues](https://github.com/sanguity/sanguity/issues) with an **anonymised** sample, never
your real file: `tools/anonymise.py` makes one (see
[Anonymising an export](https://github.com/sanguity/sanguity/blob/main/docs/anonymising-exports.md)). It's a first
pass, not a guarantee: read the copy through before you post it. Or write an importer:
[docs/importers.md](https://github.com/sanguity/sanguity/blob/main/docs/importers.md) explains how.

To try uploads without your own records first, use the [[Sample Imports]].

---

**More detail:** README:
[Supported sources today](https://github.com/sanguity/sanguity/blob/main/README.md#supported-sources-today),
[Uploading records in the app](https://github.com/sanguity/sanguity/blob/main/README.md#uploading-records-in-the-app),
[Typing records in](https://github.com/sanguity/sanguity/blob/main/README.md#typing-records-in),
[Correcting records](https://github.com/sanguity/sanguity/blob/main/README.md#correcting-records);
[docs/importers.md](https://github.com/sanguity/sanguity/blob/main/docs/importers.md),
[docs/connected-sources.md](https://github.com/sanguity/sanguity/blob/main/docs/connected-sources.md).
