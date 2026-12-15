# Plant & Vehicle Maintenance System

Maintenance tracking for plant, vehicles and small tools. The records live in Smartsheet; this folder holds the Claude skill that lets anyone log maintenance by talking to Claude.

## What is where

| Where | What |
|---|---|
| Smartsheet, workspace "L&P Workshop", folder "Plant & Vehicle Maintenance System" | Three registers (plant and machines, vans and vehicles, small tools and equipment), the Maintenance Log, the Service Schedules, Job Sheets and the fitter's job-return form |
| Dropbox | Photos and documents for each maintenance event, linked from the log row |
| `skill/lp-plant-maintenance/` | The Claude skill: `SKILL.md` (how to log events, photos, readings, due lists) and `reference/columns.json` (sheet and column IDs) |
| `lp-plant-maintenance.zip` | The same skill zipped, ready to upload to Claude |

No asset data, registrations, serial numbers or service history are kept in this repository.

## Using it

Install the skill in Claude (Settings > Capabilities > Skills > upload the zip), with the Smartsheet and Dropbox connectors switched on. Then say things like:

- "Service complete on AB12 CDE, 126,400 miles, oil and filters done" and attach photos
- "500 hour service done on the 279D at 1,810 hours"
- "What's due for service this month?"
- "When were the brakes last done on the tipper?"
- "Start tracking the new Stihl saw"
- "Raise a job: the tipper's nearside brake light is out" (then forward the WhatsApp text Claude gives you to the fitter)
- "Check for completed jobs" / "What jobs are open?" / "Job report for JOB-0003"

## How the registers work

- `Track maintenance` ticked means the asset is in the service programme. Untick it to drop an item out (it shows "Not tracked").
- `Service status` and the red/amber/green light are worked out from the last service, the current reading and the interval. An asset is due at whichever comes first: the reading interval or the time interval.
- `Compliance status` watches the MOT, thorough examination (LOLER) and calibration dates.
- `Schedule confidence` and `Intervals verified` show how far to trust the interval. Tick `Intervals verified` once the workshop has checked it against the manual for the actual machine.
