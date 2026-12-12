The **Costs** tab shows what your care cost: what your insurer's claims say, what you actually paid, your plan year's
deductible and out-of-pocket max, providers' bills, and a tax-year report. **Insurance cards** keep each plan's card
on the profile's page. Costs and insurance cards are among the newest parts of Sanguity and have had the least use:
check the figures against your insurer's statements before you rely on them.

Sanguity doesn't connect to banks, cards or HSA accounts: payments are what you type in or upload. Owners and editors
add and change things; viewers read them.

## Getting claims and payments in

- **Claims:** upload your insurer's claims under **Sources → Upload files**: UnitedHealthcare or Blue Cross Blue
  Shield `claims.json`, an EOB spreadsheet (CSV), or Blue Button (FHIR) claims from your insurer's website. A single
  claim can be typed in under **Sources → Type records in**.
- **Payments:** type one in (**Sources → Type records in**, an out-of-pocket payment with its receipt, and whether an
  HSA or FSA paid it), or upload a payments spreadsheet (below).

Every import is previewed before it's saved and can be undone from the import history. Keep your original files. See
[[Getting Records In]].

## Claims and what you paid

Costs has three views: **Summary**, **Claims** and **Payments and bills**.

**Claims** shows your insurance claims by month or year (**By month | By year**), by type of care, by provider, and
prescriptions by drug, with a searchable table and a **Denied only** filter. Its three figures are:

- **Your share**: what the insurers say you owe, before your payments.
- **Paid by insurance**.
- **Billed by providers**: list prices, before insurance.

**Payments and bills** shows what you paid out of pocket: payments typed in or uploaded, and each claim's share that
has no payment recorded yet. Each amount is counted once: a payment that arrived two ways counts once, and a claim's
share counts only until a payment is matched to it. Click a row to see where its number came from.

To match a payment to the claim it paid, open its row and choose the claim under **Paid the claim** (or **Work it out
(matched now)**). If two rows look like one payment, the row says so; choose **Same payment** or **These are two
payments**.

Premiums are always kept apart from out of pocket. Payments are tagged **HSA** or **FSA** from what they were paid
with, or as typed in.

Claims and Payments and bills follow the period in the bar above the records.

## Deductibles and plan years

To see how much of your deductible and out-of-pocket max you've met, open **Costs → Summary** and pick the year. The
Summary shows one plan or calendar year (its own choice, not the records bar's period): **Your share of claims**,
**You paid for care**, **Not yet paid** and **Insurance paid**, then premiums, HSA and FSA on lines of their own.

To add your plan year, choose **Add a plan year** under **Deductible and out-of-pocket max** and fill in **Plan year
starts**, **Deductible** and **Out-of-pocket max** (and, optionally, the family deductible and family out-of-pocket
max). Without one, the Summary goes by calendar year with no limits.

What went toward the deductible is only known where your claims say it. When they don't, the Summary says "Not said".

## Bills

To check a provider's bill against what your plan says you owe, open **Costs → Payments and bills → Bills** and choose
**Add a bill**: the date of service, the provider, the amount billed, an optional due date and, optionally, the bill's
file. Sanguity lines it up with the claim of the same provider and date of service (or the one you choose under **Its
claim**), shows any difference between what was billed and what the plan says you owe, and the payments matched to
it so far. The bill's file is kept as a document; it's never read for numbers. A bill paid in instalments shows as paid, and an unpaid bill counts as unpaid everywhere. If someone else changed a bill or an insurance plan since you opened the page, your save is refused with **Load it again**, rather than putting back what your page showed.

## Uploading a payments spreadsheet (CSV)

To bring in a year of payments at once, download a spreadsheet (CSV) yourself from your bank, card, HSA provider or
budgeting app, and upload it under **Sources → Upload files**. It needs a date, who was paid and the amount; what it
was paid with and a memo are read where it has them.

- The review lists the payments before anything is saved, and leaves out those already in the profile, so an
  overlapping export adds only what's new.
- Sanguity works out which sign is money paid out for the file as a whole. Where the file has both signs, the review
  says how it read them, with a way to flip it.
- What each payment was for (a premium, the pharmacy, dental, vision, equipment and supplies, or medical bills) is read
  from a category column, else the memo and payee. A payee or memo that says only "premium" is filed as medical spending, not as a health insurance premium: use a category such as "Health insurance premiums" (or "insurance premium" in the memo), and import the file again to re-file earlier rows.
- HSA and FSA tags come from what it was paid with.

## The tax-year report

To get a tax year's payments for your records or your tax adviser, open **Costs → Payments and bills → Tax-year
report**, pick the **Tax year** and choose **Download the zip**. The zip holds a printable summary (PDF), a spreadsheet
(CSV) of every payment, and the receipts on file. Before you download, it says the total for care and for premiums
and how many payments have no receipt.

The tax year is the calendar year unless you change **Tax year starts in** (owners and editors; also on the
profile's page under **Dashboard and labs → Dashboard → Costs**). The report says what was paid, when and to whom;
what counts for taxes is a question for a tax adviser.

## Insurance cards

To keep a plan's card handy, open the profile menu → "<name>'s profile" → **About → Insurance cards** and choose
**Add a plan…**. Fill in what the card says (the plan's name, member ID, group number, policyholder, dates, pharmacy
numbers, payer ID, phone numbers, website), and add a photo of each side: take one with the phone's camera or choose
one. The card is found in the photo and cropped on your device (**Adjust corners…** if it's missed); only the cropped
card is sent. Where a photo was taken, and the phone it was taken with, are taken out before it's kept.

- **Read the card** suggests what the card says, using the server's text recognition when an admin has turned it on
  (**Settings → Install → General → Text recognition**). Your imported claims can suggest a plan too. Each suggestion is
  shown under its field to use or leave; none goes in by itself.
- **Show at the desk** shows a card full screen for a phone held out at a front desk: tap or swipe for the back, with
  the member ID and group number large. It keeps the screen on where the browser can. The command palette opens it
  too, and it works offline if this device keeps an offline copy of the records.
- A plan whose end date has passed is listed under **Past**.
- **On the emergency card**: each plan's name, member ID and group number, and what else you tick, without the photos.
  A plan that has ended isn't on it. See [[Emergency Card]].

Cards are encrypted like the records, and the member ID is never written in the activity log. A share link shows them
only if its owner ticks **Insurance cards**. They go with the profile's export.

More detail: [README: What you get](https://github.com/sanguity/sanguity/blob/main/README.md#what-you-get),
[Supported sources today](https://github.com/sanguity/sanguity/blob/main/README.md#supported-sources-today),
[Typing records in](https://github.com/sanguity/sanguity/blob/main/README.md#typing-records-in)
