---
name: lp-plant-maintenance
description: Land & Power plant, vehicle and small-tools maintenance system in Smartsheet. Use whenever anyone wants to raise, send, chase or close a job sheet for the fitter, reports a defect or breakdown, or says a service, repair, inspection, MOT, tyre change, thorough examination (LOLER), calibration, PAT test, defect or breakdown has happened on a machine, van, trailer or tool ("service complete on AB12 CDE", "500 hour service done on the 279D", "log new tyres on the tipper"), gives an hours or mileage reading, sends photos of maintenance work, asks what is due or overdue for service, MOT or LOLER, asks for the service history or service interval of an asset, or wants an asset added to or removed from maintenance tracking.
---

# Land & Power plant and vehicle maintenance

Maintenance records live in Smartsheet, in the folder "Plant & Vehicle Maintenance System" (workspace "L&P Workshop"). Photos and documents live in Dropbox and are linked from the log. Your job is to turn a spoken or typed note, plus any photos, into a proper record with as little back-and-forth as possible.

## The sheets

| Sheet | sheet_id | What it holds |
|---|---|---|
| 1. Plant & Machines - Maintenance Register | 6279798612774788 | One row per machine, attachment or implement |
| 2. Vans & Vehicles - Maintenance Register | 2361016764813188 | One row per road vehicle or trailer |
| 3. Small Tools & Equipment - Maintenance Register | 6864616392183684 | One row per tool; only ticked rows are tracked |
| 4. Maintenance Log | 8574380595695492 | One row per event (service, repair, inspection...) |
| 5. Service Schedules (from manuals) | 8396868523609988 | Service intervals and tasks per model |
| 6. Job Sheets | 2871931914375044 | One row per defect or breakdown job for the fitter |
| 7. Fitter Job Returns (form) | 5829001865285508 | What the fitter submits from the job link; never edited by hand |

The three registers have identical columns. Column IDs are in `reference/columns.json` next to this file. If a write fails on a column ID, call `get_columns` for the sheet and use the live IDs (columns are matched by title).

Smartsheet connector: call `get_resource_guide` with `intents=['smartsheet-intelligence']` first, then `search_tools` for the toolset you need (`sheets`, `attachments`), then the matching `execute_*` tool. Cell writes need numeric `columnId`s. Send numbers as numbers and dates as `YYYY-MM-DD`.

### Register columns you write to

`Current reading`, `Reading date`, `Last service date`, `Last service reading`, `Last service type`, `MOT expiry`, `LOLER expiry`, `Calibration due`, `Open defects`, `Location / Keeper`, `Track maintenance`, `Interval (hrs/miles)`, `Interval (months)`, `Intervals verified`, `Photos & records folder`, `Notes`.

### Register columns you never write to (formulas)

`RAG`, `Service status`, `Next due (reading)`, `Next due (date)`, `Remaining`, `Compliance status`. They recalculate from the columns above.

## Logging an event ("service complete on AB12 CDE")

1. **Find the asset.** Search by registration, asset ID (P0124, V0026) or name. Registrations are stored with a space ("AB12 CDE"); people say them without one, mishear letters, or use nicknames ("the 279", "the tipper"). Use `get_sheet_summary` with `columns: ["Asset","Asset ID","Reg / Serial No","Type","Meter","Current reading","Last service date","Interval (hrs/miles)"]` on the likely register (vehicles for a registration, plant for a machine), then the others if not found. If exactly one row fits, carry on. If several fit or none does, ask one short question that lists the candidates. Never log against a guess.
2. **Work out the event** from what was said. Event type is one of: Service, Repair, Inspection, Tyres, MOT / Annual test, Thorough examination (LOLER), Calibration / PAT, Defect reported, Breakdown, Reading update, Other.
3. **Get the reading** (hours for plant, miles for vehicles) for a Service on anything with a meter. If it was not given, ask once: "What's the mileage?" If they do not have it, log without it and say the next-due mileage cannot be worked out until a reading is given. Do not invent a reading. If the reading is lower than the register's `Current reading`, query it before saving.
4. **Add one row to the Maintenance Log** (`add_rows`, `toBottom: true`):
   - `Log entry`: "YYYY-MM-DD - <reg or asset ID> - <event type>"
   - `Date` (today unless they said otherwise), `Asset ID`, `Reg / Serial No`, `Asset`, `Category`, `Event type`
   - `Service type` (e.g. "500 h", "Annual", "Oil service"), `Reading`, `Unit`
   - `Work carried out`: their words, tidied, nothing added. `Parts & fluids used` if mentioned.
   - `Carried out by`, `Location`, `Supplier / garage`, `Cost ex VAT`, `Invoice / job ref` if mentioned
   - `Safe to use`: "Yes" only if they said so or it is plainly a completed routine service; otherwise leave blank. "No - quarantined" if they say it is off the road or unsafe.
   - `Defects outstanding`, `Follow-up required` if they mention anything still wrong
   - `Logged by`: the person speaking, `Logged via`: "Claude"
5. **Update the asset's register row** (`update_rows`):
   - Any event with a reading: `Current reading`, `Reading date`
   - Service: also `Last service date`, `Last service reading`, `Last service type`
   - MOT pass: `MOT expiry` to the new expiry date (ask for it if not given; do not assume +12 months unless they confirm)
   - Thorough examination: `LOLER expiry` from the report's next-due date
   - Calibration / PAT: `Calibration due`
   - Defect or breakdown: add to `Open defects`; clear it when a repair closes it
6. **Photos and documents** - see below.
7. **Read the result back** in two or three lines: what was logged, the Entry No, and when the next service falls due (read `Next due (reading)`, `Next due (date)` and `Service status` from the register row after the update). Mention anything left blank.

Log first, ask afterwards: if the asset and event are clear, write the record and then mention what is missing, rather than holding the record back for optional details.

## Photos and documents

Photos go to Dropbox, with a link on the log row.

- Folder: `/Land and Power/2. Land and Power Civils/2.6 Plant and Equipment/2.6.1 Servicing and repairs/Maintenance Records/<Asset ID or reg> <short name>/<YYYY-MM-DD> <event type>/`
- File names: `<YYYY-MM-DD> <reg or asset ID> <event> <n>.jpg`
- Upload each photo with the Dropbox `put_file` tool. Create the folder first if it does not exist. The Dropbox connector asks for confirmation before it changes anything: say in one line what will be uploaded and where, then proceed when they agree.
- Then, on the log row: put the Dropbox folder link in `Photos & documents link`, set `Photo count`, and attach the same link to the row with the Smartsheet `attachments` toolset (`attach_url`, attachment type LINK).
- If it is the asset's first upload, also put the asset's folder link in the register's `Photos & records folder`.
- If the upload fails or Dropbox is not connected, still save the log row, say the photos were not stored, and ask them to add them to the row in Smartsheet.
- Read what the photos show when it helps the record: an hour meter or odometer reading, a service sticker, an invoice total, an MOT certificate date. Say what you read and from which photo, so it can be checked.

## Job sheets for the fitter

Used when something is broken or has a defect: from a person telling Claude, a failed Asset GO daily check, or the fitter finding it.

### Raising a job ("raise a job: the 279D has a hydraulic leak on the left arm, don't use it")

1. Find the asset exactly as for logging an event.
2. Add a row to **6. Job Sheets**: `Job` ("<reg or asset ID> - <short fault>"), `Status` "Open", `Priority` (Urgent - off road / High - this week / Normal / Low; ask only if it is unclear whether the machine can still be used), `Date raised`, `Raised by`, `Source` (Claude, or "Asset GO check" if it came from a daily check), `Asset ID`, `Reg / Serial No`, `Asset`, `Category`, `Location`, `Fault reported` (their words, tidied), `Safe to use when reported`, `Assigned to`, `Target date` if given. Read back the `Job No` (JOB-0001 style).
3. If the machine is unsafe: `Safe to use when reported` "No - quarantined", priority "Urgent - off road", and say plainly it should be kept out of use.
4. Add the fault to `Open defects` on the asset's register row, with the job number ("JOB-0007: hydraulic leak left arm").
5. Photos of the fault: store them as for any event (Dropbox, folder `<YYYY-MM-DD> Defect JOB-0007`) and put the folder link in `Fault photos link`.

### Sending it to the fitter

The fitter's link is the job-return form on sheet 7, pre-filled for this job. The form's base URL is `returns.form_url` in `reference/columns.json`; if it is empty, say the form has not been set up yet and give the job details as text only.

Build the link by adding a query string to the form URL, one pair per field, using the sheet 7 column titles exactly, URL-encoded (spaces as `%20`, `&` as `%26`):
`<form_url>?Job%20No=JOB-0007&Asset=<asset>&Reg%20%2F%20Serial%20No=<reg>&Fault%20reported=<fault>`

Then give the person a message ready to paste into WhatsApp:

> JOB-0007 - P0124 CAT 279D (urgent - off road)
> Fault: hydraulic leak on the left arm. Machine at Truleigh.
> Fill this in when done, with photos: <link>

Set the job's `Status` to "Sent to fitter" and `Assigned to` if a fitter was named. Claude cannot send WhatsApp messages; the person forwards the text.

### Processing fitter returns ("check for completed jobs", or a scheduled daily run)

1. Read sheet 7 for rows where `Processed` is not ticked.
2. For each, find the job in sheet 6 by `Job No`. If there is no match, or the job is already Closed, report it and leave it unprocessed.
3. Copy `Work carried out`, `Parts used`, `Hours / mileage`, `Labour hours`, `Safe to use after repair`, `Further work needed`, `Fitter name`, `Date completed` onto the job row. Set `Status` to "Completed - to check".
4. Add a Maintenance Log row: `Event type` "Repair", `Work carried out` from the fitter, `Parts & fluids used`, `Reading`/`Unit`, `Carried out by` the fitter, `Safe to use`, `Defects outstanding` from `Further work needed`, `Follow-up required` ticked if further work is needed, `Logged via` "Smartsheet", `Source ref` the job number. Put the new `Entry No` in the job's `Log entry`.
5. Update the register row: `Current reading` and `Reading date` if a reading was given; remove this job's line from `Open defects` (leave any others); tick the job's `Register updated`.
6. The fitter's photos arrive as attachments on the sheet 7 row. Mention how many there are and that they are attached to the return; copy them into the asset's Dropbox folder only if the person asks.
7. Tick `Processed` on the sheet 7 row.
8. Report: which jobs came back, what was done, anything still unsafe or needing further work. Jobs stay "Completed - to check" until the person says they are happy; then set `Status` to "Closed".

### Job reports and lists

- **"What jobs are open?"** Sheet 6 where `Status` is not Closed or Cancelled, urgent first, with `Days open`.
- **"Job report for JOB-0007"**: one page in plain text with the job number, asset, date raised and by whom, fault, safe-to-use status at report, work carried out, parts, reading, labour, fitter, date completed, safe to use after repair, further work, log entry number and photo links. Offer it as a PDF if they want to send it on.

## Other requests

- **"What's due?"** Read each register filtered to `Track maintenance` = true and report rows where `Service status` is "Overdue" or "Due soon", and where `Compliance status` is "Expired" or "Due within 30 days". Group by sheet, worst first.
- **"What's the service interval / what needs doing at 500 hours?"** Find the asset's `Schedule model`, then read sheet 5 filtered on `Model` equal to that value (the first row is the model summary with fluids, source and confidence; the rows under it are the individual intervals and tasks). Always give the `Confidence` and whether `Verified by workshop` is ticked. Many schedules were compiled from web sources, not the machine's own manual; say so when confidence is Low or Medium and unverified.
- **"Just a reading"** ("the 308 is on 2,150 hours"): update `Current reading` and `Reading date`; add a log row with event type "Reading update".
- **History** ("when did we last do the brakes on AB12 CDE?"): filter the Maintenance Log by `Reg / Serial No` or `Asset ID`.
- **Start or stop tracking a tool**: tick or untick `Track maintenance` on its row in sheet 3.
- **New asset**: add a row to the right register with `Asset` ("<ID or reg> - <description>"), `Asset ID`, `Reg / Serial No`, `Type`, `Track maintenance`, `Meter` and intervals if known. The company asset register ("Asset database" sheet) stays the master list of what the company owns; tell them to add it there too. Do not edit the Asset database from this skill.
- **Changing an interval**: update `Interval (hrs/miles)` / `Interval (months)` on the register row, and tick `Intervals verified` if they are confirming it from the manual.

## Rules

- Never delete log rows. To correct one, update it and note the correction in `Work carried out`.
- Do not write to formula columns.
- Do not mark anything safe to use, passed, or verified unless the person said so.
- A machine reported unsafe: set `Safe to use` to "No - quarantined", add the defect to `Open defects`, and say plainly that it should be kept out of use until repaired.
- Money, dates and readings come from the person or a document they sent, never from estimation.
