## Timeline Creator — Quick Tutorial

This small project renders a horizontal timeline in the browser and lets you import/export tasks via CSV and download a PNG of the result.

### Contents

- `timeline.html` — Single-file web app (HTML + JS) that draws the timeline on a canvas and provides import/export controls.
- `timeline_example.csv` — Example CSV you can import to see sample tasks.

## Table of contents

- Quickstart
- Preview locally (browser)
- CSV format & parsing notes
- Example
- Tips & troubleshooting
- Contributing & License

## Quickstart

1. Open `timeline.html` in your browser. On Windows PowerShell run:

```powershell
Invoke-Item .\timeline.html
```

Or double-click the file in Explorer.

2. Click "Upload CSV File" and select a CSV (see format below).
3. Optionally set Start Date / End Date and click "CREATE / UPDATE MAIN TIMELINE".
4. Add tasks manually (task text, timestamp, height) and click "+ ADD TASK".
5. Export: click "💾 Save as CSV" (to save tasks) or "📥 Download as PNG" (to save the canvas image).

## Preview locally (recommended)

If you want to preview the page while developing or to avoid double-click security restrictions, serve the folder with a tiny HTTP server.

Using Python (works in PowerShell if Python is installed):

```powershell
python -m http.server 8000
# then open http://localhost:8000/timeline.html in your browser
```

Or open directly from PowerShell after starting a server:

```powershell
Start-Process "http://localhost:8000/timeline.html"
```

If you use VS Code, the Live Server extension also works well.

## CSV format & parsing notes

The app now supports timeline ranges and tasks that can be a single timestamp or a date range. The CSV format was updated to include full ISO timestamps and an optional task end timestamp.

Structure

- Optional: `start_date,<ISO timestamp>` (e.g. `start_date,2026-02-01T00:00:00.000Z`)
- Optional: `end_date,<ISO timestamp>`
- Header (required for tasks): `task_text,start_timestamp,end_timestamp,height`
- Task rows: `"Task description","<ISO start timestamp>","<ISO end timestamp or empty>",<height>`

Parsing details and limitations

- The importer still uses a simple split by comma and trims surrounding double-quotes. It expects four columns for task rows (text, start, end, height). Fields containing unescaped commas or embedded newlines may break parsing.
- `start_timestamp` and `end_timestamp` are parsed with JavaScript's `Date`. Use ISO 8601 (e.g. `2026-03-04T16:25:00.000Z`). `end_timestamp` may be an empty string `""` for single-date tasks.
- `height` is a number: positive places the marker/ bar above the timeline, negative below. The UI slider accepts values in approximately the -4..+4 range.
- If `end_timestamp` is present and later than `start_timestamp`, the task renders as a range (a filled bar). If it's empty or not valid, the task renders as a single point.
- To include quotes in task text, escape them as `"` inside the field and wrap the whole field in quotes.

If you need robust CSV parsing (quoted fields with commas, newlines inside fields), consider pre-processing your CSV with a proper CSV library or updating `timeline.html` to use a parser like PapaParse.

## Example

Here is the example included in `timeline_example.csv` (the project root contains `timeline_example.csv`):

```
start_date,2026-02-01T00:00:00.000Z
end_date,2026-04-30T00:00:00.000Z
task_text,start_timestamp,end_timestamp,height
"task0","2026-02-11T16:25:00.000Z","",1.5
"long task 1","2026-02-28T17:04:00.000Z","2026-03-06T17:04:00.000Z",3
"task1","2026-03-04T16:25:00.000Z","",1
"long task 2","2026-03-14T17:04:00.000Z","2026-04-10T17:04:00.000Z",3
"task3","2026-03-19T16:25:00.000Z","",-2
```
