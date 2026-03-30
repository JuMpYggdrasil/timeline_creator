## Timeline Creator — Quick Tutorial

This small project renders a horizontal timeline in the browser and lets you import/export tasks via CSV and download a PNG of the result.

![Timeline](timeline-2026-03-30_result.png)

### Files in this repository
- `timeline.html` — Single-file web app (HTML + JS) that draws the timeline on a canvas and provides import/export controls.
- `timeline-2026-03-30_example.csv` — Example CSV you can import to see sample tasks.

### Quickstart
1. Open `timeline.html` in your browser. On Windows PowerShell you can run:

   Invoke-Item .\timeline.html

   Or simply double-click the file in Explorer.
2. Use the "Upload CSV File" button to import tasks (see CSV format below).
3. Optionally edit the Start Date / End Date and click "CREATE / UPDATE MAIN TIMELINE".
4. Add tasks manually using the form (task text, timestamp, height) and click "+ ADD TASK".
5. When ready, click "💾 Save as CSV" to export your tasks or "📥 Download as PNG" to save the canvas as an image.

### CSV format (supported by the app)
The app expects a simple CSV where the first two lines can set the timeline range, followed by a header and task rows.

Required structure:

- Optional first line: `start_date,YYYY-MM-DD`
- Optional second line: `end_date,YYYY-MM-DD`
- Then a header: `task_text,timestamp,height`
- Each task row: `"Task description","<ISO timestamp>",<height>`

Notes:
- `timestamp` is parsed by JavaScript's `Date`, so ISO timestamps like `2026-03-15T10:00:00.000Z` are safe.
- `height` is a numeric value. Positive values place the task above the timeline, negative values place it below. Typical values in the UI range from -4 to +4.
- Task text may be quoted. The importer uses a simple comma split and trims surrounding quotes.

Example (this project includes the same example as `timeline-2026-03-30_example.csv`):

```
start_date,2026-02-01
end_date,2026-04-30
task_text,timestamp,height
"task0","2026-02-15T00:00:00.000Z",2
"task1","2026-03-02T03:00:00.000Z",1.5
"task2","2026-03-04T03:00:00.000Z",1
"task3","2026-03-12T03:00:00.000Z",-2
"task4","2026-03-16T03:00:00.000Z",1.5
"task 5","2026-04-10T03:00:00.000Z",-3
```

### Tips and troubleshooting
- If your CSV import doesn't show tasks, check the console (DevTools) for parse errors and ensure timestamps parse to valid dates.
- Use the Start/End date controls to set the visible range before rendering the timeline if tasks fall outside the default range.
- Exported CSV uses ISO timestamps so re-importing preserves ordering and times.

### License & Contact
This project has no license file in the repo. If you want a permissive license, consider adding an `MIT` or `Apache-2.0` license file.

If you want me to expand this README with usage screenshots, a contributor guide, or automated tests, tell me which you'd like next.
# timeline_creator
timeline_creator
