The sample imports pack, `sanguity-sample-imports.zip`, is a set of made-up exports for trying Sanguity's uploads
without your own records. Every person, provider, clinic, insurer and value in it is fictional. The files are the
importers' own test samples (`tests/fixtures/importers/` in the repository), one zip per kind of export, with a
README saying what each brings in and what the review is expected to say.

## Get the pack

Download `sanguity-sample-imports.zip` from the assets of the
[0.2.1 release](https://github.com/sanguity/sanguity/releases/tag/v0.2.1), the release that carries the pack (0.3.0 and 0.3.7 don't attach it), and unzip it once. It holds a
`sanguity-sample-imports/` folder with a `README.md` and 27 numbered zips, `01-epic-mychart-export.zip` to
`27-sanguity-data-folder.zip`. Don't unzip those: each one is a single upload.

Or build it from a checkout of the repository at 0.3.7 (Python 3, standard library only), which makes the pack from that version's own test samples:

```sh
python3 -I tools/make_samples.py [OUT_DIR]      # default dist/ (not committed: .gitignore)
```

## Import a sample

1. Make a profile to test in: profile menu → **New profile** (any name). The samples are different made-up people, so a
   profile each keeps them apart. Several in one profile also works, to see how sources sit together.
2. **Sources → Upload files**: drop a numbered zip on the page, or pick it. There's no need to unzip it first; a phone
   can upload the zip as it is.
3. Sanguity recognises the kind of file and shows a review: what's new, what's already there, and any notes about what
   it left out. Save it from the review.
4. Look where the pack's README says the records land (the Timeline, Labs, Body and activity, or Costs).

Undo is in the message after saving, and in **Sources → Import history**. When you're done, an owner can delete the
test profile from the profile's page.

Some samples are messy on purpose (a row with a date that can't be read, a document with no date). The review says
what it skipped; the pack's README lists those notes, so you know they're expected.

## What's in it

| Zips | Kind of export |
|---|---|
| 01 | Epic MyChart "download my record" export |
| 02–03 | Apple Health exports: one with Health Records from a hospital, one with Apple Watch ECG recordings |
| 04–06 | C-CDA health summaries (XML) |
| 07–08 | CareSpace / OncoEMR portal exports |
| 09–14 | FHIR: a "patient everything" bundle, a portal download, NDJSON, Apple Health's clinical records, one test in two units, Medicare Blue Button claims |
| 15–17 | Insurance claims: Blue Cross Blue Shield, UnitedHealthcare, an EOB spreadsheet (CSV) |
| 18 | A payments spreadsheet (CSV) |
| 19–23 | Lab results spreadsheets in five shapes (US, European, tab-separated, Excel UTF-16, ambiguous dates) |
| 24–25 | Quest and Labcorp lab report PDFs (**Experimental**, as PDF lab reports are) |
| 26–27 | Sanguity's own **Export everything**, and a data folder from an older install |

## Worth trying

- Upload the same zip twice: the second review says it's all already there.
- Undo an import from its message or **Sources → Import history**, then upload it again.
- 19 to 23 in one profile: the same kind of file in five shapes.
- 01 and 26 in a profile with the demo data (**Settings → Install → General → Demo profile** adds one) to see sources
  side by side.

Found something wrong? Report it on [GitHub Issues](https://github.com/sanguity/sanguity/issues).

For your own records, see [[Getting Records In]].

---

**More detail:** the pack's README,
[tools/sample-imports-README.md](https://github.com/sanguity/sanguity/blob/main/tools/sample-imports-README.md);
[tools/make_samples.py](https://github.com/sanguity/sanguity/blob/main/tools/make_samples.py);
[docs/importers.md, Fixtures and tests](https://github.com/sanguity/sanguity/blob/main/docs/importers.md#fixtures-and-tests);
README:
[Supported sources today](https://github.com/sanguity/sanguity/blob/main/README.md#supported-sources-today),
[Uploading records in the app](https://github.com/sanguity/sanguity/blob/main/README.md#uploading-records-in-the-app).
