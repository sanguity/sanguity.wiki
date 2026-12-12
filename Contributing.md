Thanks for helping. Sanguity holds people's medical records, so a few rules are firm; the rest is ordinary
open-source practice. Questions are welcome as issues.

**Never attach real records to an issue or pull request.** Issues are public and stay online.

## Reporting a bug or an idea

Use the forms on GitHub:

- [Bug report](https://github.com/sanguity/sanguity/issues/new?template=bug-report.yml)
- [Feature request](https://github.com/sanguity/sanguity/issues/new?template=feature-request.yml)
- An export that doesn't import: [portal-support issue](https://github.com/sanguity/sanguity/issues/new?template=portal-export.yml),
  with an anonymised sample (below)

Say which version you run (your menu shows it, with **Copy details for a bug report**) and what you did. Screenshots should show the demo
profile's fictional data, never yours.

## Reporting a security problem

**Don't open a public issue for a vulnerability.** Report it privately:

- on GitHub, **Security → Report a vulnerability** on the repository, or
- by email to **security@sanguity.com**.

Include what you found, how to reproduce it, and which version or commit you tested. You'll get an acknowledgement
within a week. Please give a reasonable time to ship a fix before disclosing publicly.

In scope: the code in the repository and its default Docker setup. Weaknesses in a particular install's reverse
proxy, network or host are not, but say so if the defaults make a common setup unsafe. A way `tools/anonymise.py`
leaves something identifying in its copy is worth reporting too.

## Sharing a sample export: the anonymiser

An importer is written from samples, but a sample holds your health records. `tools/anonymise.py` makes a copy with
names, identifiers, addresses, dates and notes changed, keeping the shape Sanguity reads so the copy still imports.
It's one file with Python 3.12 or later, no dependencies, and never connects to anything. The original is never
changed.

```sh
python3 anonymise.py ~/Downloads/MyChart.zip                  # writes MyChart-anonymised.zip beside it
python3 anonymise.py ~/Downloads/apple_health_export -o sample  # a folder gives a folder
python3 anonymise.py results.csv --jitter 10                   # one file gives one file; values moved too
```

**It is a first pass, not a guarantee.** Free text in particular can't be cleaned reliably by a program. Before you
share the copy:

1. Read the report, and open every file it lists under "Look these over".
2. Read the copy itself, a file of each kind at least, and every note it kept.
3. Search the copy for your names, family members' names, your birth date written several ways, your street and town,
   phone number, email, and record and member numbers.
4. Look at the file and folder names.
5. Keep it small: a few records of each kind show the format.
6. If you're not sure it's clean, don't attach it. Describe the files instead.

## Writing an importer

An importer reads one kind of export and is **one Python file** in `server/importers/` plus **a fictional test
fixture**; nothing else needs to change.

- The module sets `NAME` and `LABEL` and defines `detect(files)`, a quick 0.0 to 1.0 score of how sure it is the
  upload is its format, and `parse(files)`, which returns the records and any warnings. Copy
  `server/importers/sanguity.py`, the smallest one, to start.
- Give events and lab series a stable **source key** wherever you can, so the import preview spots duplicates, a
  later import updates records in place, and corrections made in the app find their event again.
- Treat every upload as hostile, use the standard library where you can, and keep the output deterministic.
- Put sample uploads under `tests/fixtures/importers/<NAME>/`. `tests/test_importers.py` checks the registry picks
  your importer for them. Add `tests/test_importer_<name>.py` for edge cases.

## Development setup

You need Python 3.12 or later. Everything runs on the **fictional demo data**; you never need real records to develop.

Fork the repository on GitHub (**Fork**, top right), then clone your fork and add this one as `upstream`, to stay
current with it:

```sh
git clone https://github.com/<your-name>/sanguity.git && cd sanguity
git remote add upstream https://github.com/sanguity/sanguity.git   # later: git fetch upstream && git rebase upstream/dev
pip install --require-hashes -r requirements-dev.txt && playwright install chromium   # exact, hash-checked versions
python3 -I demo/generate.py dev-data/build --watch dev-data/watch                       # fictional demo data
SANGUITY_DATA=dev-data SANGUITY_KEY_FILE=dev-keys/data_key SANGUITY_RECORDS=dev-data/records \
  SANGUITY_WATCH_FILE=dev-data/watch/daily.json SANGUITY_SERVE_STATIC=1 HOST=127.0.0.1 PORT=8000 python3 -m server
```

Open `http://127.0.0.1:8000/` and enter the setup code from the output to create the first account; it owns the demo
records. `dev-data/` and `dev-keys/` are ignored by git.

## Running the tests

CI runs every test suite on each pull request that can affect it. Run the ones your change touches before you push,
for example:

```sh
python tests/test_api.py               # sign-in, sessions, roles, sharing, documents
python tests/test_uploads.py           # who may upload, refused paths and zips, limits, encryption, export
python -m unittest discover -s tests -p "test_importer*.py" -v   # the registry and every importer's fixtures
python tests/test_anonymise.py         # tools/anonymise.py: every fixture's copy imports the same, nothing of it left
python tests/browser_check.py          # headless browser: every tab, the drawer, pan/zoom, every page at 375 px,
                                       # axe-core's WCAG 2.2 AA rules and a keyboard walk (docs/accessibility.md);
                                       # --part views for one of its parts, as CI runs each (--parts lists them), and
                                       # BROWSER_CHECK_FULL=1 for every width of its size sweeps, as CI does nightly
```

The whole Docker install, through nginx, as CI does too:

```sh
docker compose up -d --build && python3 tests/docker_smoke.py --code <setup code from docker compose logs app>
```

CONTRIBUTING.md lists every suite.

## Rules the project keeps

- **Fictional data only, never real records**: not in fixtures, screenshots, tests, issues, pull requests or commit
  messages.
- **Hash-checked dependencies, regenerated with uv.** Don't edit `requirements.txt` or `requirements-dev.txt` by hand.
- **Strict Content Security Policy: no inline script.**
- **Encrypt anything health-related**, in the database and on disk.
- **Every route says who may call it.**
- **No outside requests.** A feature that needs one is opt-in.
- **Not medical advice.** Sanguity shows what the records say; it doesn't diagnose, interpret or recommend, and its
  wording shouldn't either.

## Branches

`main` is the latest release, so its README and docs match what people install; only a release or a `hotfix/...` fix goes into it. `dev` is where the next release is built, and every pull request targets it.

## How changes are reviewed

1. Importers, condition presets, lab names and spellings, and "What is this test?" pages are welcome as pull requests. For anything else, a small fix too, ask in the issue first (open one if there is none) and wait for a maintainer's yes. A pull request nobody agreed to may be closed without review.
2. Work on a branch in your fork, push it there, and open a pull request from it against **`dev`** of
   `sanguity/sanguity`. Keep it to one change, say what it does and why, link the issue (`Closes #123`), and include
   a screenshot of the demo data for a visible change. Tick **Allow edits by maintainers**, so a small fix can be
   made on your branch rather than asked for.
3. Update the README or the docs in the same pull request when behaviour changes.
4. CI must pass. For an outside contributor's pull request, GitHub waits for a maintainer to approve its CI run before it starts. A maintainer reviews it, and for a front-end change also tries it at phone width (375 px) and in dark
   mode.
5. Once approved, a maintainer squash-merges it.

By contributing you agree that your contribution is licensed under the GNU AGPL v3.0, like the rest of Sanguity.

---

More detail: [CONTRIBUTING.md](https://github.com/sanguity/sanguity/blob/main/CONTRIBUTING.md),
[SECURITY.md](https://github.com/sanguity/sanguity/blob/main/SECURITY.md),
[docs/importers.md](https://github.com/sanguity/sanguity/blob/main/docs/importers.md),
[docs/anonymising-exports.md](https://github.com/sanguity/sanguity/blob/main/docs/anonymising-exports.md),
[README: Development](https://github.com/sanguity/sanguity/blob/main/README.md#development)
