# Corgi · Time tracker for Herdr

<p align="center"><img src="docs/screenshots/hero.webp" width="100%" alt="Corgi Time tracker: the popup with today's timeline in a Herdr window, in front of the November sheet of the timesheet workbook" /></p>

<p align="center"><sub>✓&nbsp;Free,&nbsp;MIT &nbsp;·&nbsp; ✓&nbsp;Runs&nbsp;locally &nbsp;·&nbsp; ✓&nbsp;herdr-app&nbsp;0.1.16+</sub></p>

Part of [Corgi](https://github.com/saefty/herdr-corgi), a set of Herdr mods that plug into each other.

A chip in your Herdr bar shows how long you have worked today. It counts by itself while you are at the
keyboard and working: in Herdr, in a work app, or while your agents run. Click it for the day's timeline,
your week against its target, and buttons to pause, correct or open the timesheet. Every day lands in an
Excel workbook, one sheet per month, and changes you make in that workbook are kept.

Every picture on this page shows invented projects and times: the real app in a test window, and the workbook made
from that data.

## What it does

### Today's hours

**How long have I worked today?** The chip next to your tabs says it ("● 2:24"), green while it counts. Click it
to see the day.

![The popup in a Herdr window: 2:24 today, Tracking, a timeline from 08:00 to 18:00 with two segments, Start 07:30 corrected, End 10:07, Breaks 0:13, This week 10:49 of 40 h, and the buttons Pause, Not work, Edit and Open Excel](docs/screenshots/popup.webp)

- The timeline shows today's segments; under it start, end, breaks and net, and the week against your target.
- If you started before you opened the laptop, correct Start with Edit; the picture shows 07:30, marked with ✎. "Use tracked times" drops the
  correction.
- Pause stops counting for the rest of the day. Not work drops the running segment and pauses until Resume.

### The timesheet

**Where do the hours end up?** They go into an Excel workbook, one row per day and a sheet per month, written while
you work.

![The month sheet of the workbook: one row per weekday in November with date, weekday, start, end, breaks, net work, segments, the projects and a note; the corrected start 07:45 on 2026-11-17 is in italics](docs/screenshots/workbook.webp)

- Projects are the Herdr spaces you worked in. A Weeks sheet sums each week against your target hours.
- Change Start, End, Breaks or Note in Excel and the tracker reads it back and keeps it, shown in italics. Clear a
  cell to go back to the tracked value.
- It never writes the workbook while it is open, and nothing leaves your machine.

## Details

### Use cases

- **The monthly timesheet.** Open the workbook: one row per day with start, end, breaks, net work and the
  Herdr spaces you worked in. A Weeks sheet sums each week against your target hours.
- **You started before you opened the laptop.** Click Edit in the popup and set Start to 07:30. Or change
  the cell in Excel: the tracker reads it back and keeps it from then on, shown in italics.
- **Your agents work while you read docs in a browser.** Agent time counts as long as you are at the
  keyboard, whatever app is in front.
- **A private errand on the work laptop.** Not work drops the running segment and pauses until you press
  Resume. Pause stops counting for the rest of the day.
- **Coffee and meetings away from the desk.** After 2 minutes without input nothing counts, and the segment
  ends at your last input. Gaps under 10 minutes are bridged.
- **Work and private projects in one Herdr.** With a small mod of your own that sorts your spaces into setups,
  only the setups you name count.


### Features

- Samples every 30 s: macOS idle time (`ioreg`) and the frontmost app (`lsappinfo`). It needs no
  accessibility or screen recording permission.
- A sample counts as work when you are not idle and a work app is frontmost, Herdr is frontmost, or an agent is
  working.
  With such a mod, Herdr and agents count only in the setups you choose.
- The chip goes into a bar as a block, or floats over any layout.
- Optional: the Herdr window's title names the project being tracked, for window switchers and other time
  trackers that read window titles (`window_title`, off by default).
- The popup shows today's segments on a timeline, start, end, breaks, net, the week's progress, and what
  counted (Herdr, Agents, apps, spaces).
- Edit corrects today's start, end, breaks and note. "Use tracked times" drops the corrections.
- The workbook is written with Python's standard library: a sheet per month, a Weeks sheet, Net and the
  totals as formulas. Labels in English or German.
- Your edits to Start, End, Breaks and Note in the workbook become corrections. Clear a cell to go back to
  the tracked value. Rows you add for days without tracking stay.
- It never writes the workbook while it is open (`lsof`, or Excel's lock file while Excel runs) and retries
  after you close it. The file `timetrack-data/xlsx.hold` stops all writes.
- Data stays on your machine: one JSON line per segment, a file per month, kept for 24 months. It makes no network calls.
- One background process, which keeps sampling when Herdr quits (then only work apps count). It restarts
  itself when `track.py` changes.


## Works with

The time tracker, [Go to](https://github.com/saefty/herdr-corgi-goto), the
[chat bar](https://github.com/saefty/herdr-corgi-chatbar) and [PR review](https://github.com/saefty/herdr-corgi-pr-review)
are separate mods; each works alone.

- A small mod of your own that sorts your spaces into setups (work, personal) for Go to and the chat bar can
  also tell the tracker which setups count.
- PR review does not talk to the tracker. Time you spend reviewing in Herdr counts like any other Herdr time.

## Requirements

- macOS, for `ioreg`, `lsappinfo`, `lsof`, `pgrep` and `open`.
- `python3` on your PATH, standard library only.
- The Herdr app, 0.1.16 or newer.

On Linux the tracker runs and writes the workbook, but it sees neither idle time nor the frontmost app.
Then only working agents count, also while you are away, and Open Excel fails (it calls macOS `open`). Windows is not
supported.

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Add the mod</b><br /><sub>With <a href="https://github.com/saefty/herdr-corgi">Corgi</a>: <code>corgi enable timetrack</code>. By hand: copy <code>mods/timetrack</code> to <code>~/.config/herdr-app/mods/</code>. There are no keys to merge.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Place the chip</b><br /><sub>In a bar or floating, with one of the blocks below. The chip starts the tracker.</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>Check it</b><br /><sub>Corgi does this for you. By hand: <code>herdr-app check ~/.config/herdr-app/mods/timetrack</code>.</sub></td>
</tr>
</table>

Or tell your agent: `Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/saefty/herdr-corgi-timetrack/tree/main`

By hand, step by step:

1. Copy `mods/timetrack` to `~/.config/herdr-app/mods/`.
2. Place the chip. Herdr's own layouts are read-only, so clone yours first:
   `herdr-app do layout.clone '{"name":"main","as":"my-main"}'`, then edit
   `~/.config/herdr-app/layouts/my-main.json`.

   In a bar: wrap the tab bar block in a row and add the chip beside it.

   ```json
   { "id": "tabs-row", "type": "row", "size": { "px": 42 }, "resizable": false, "children": [
     { "id": "tabs", "type": "block", "window_drag": true, "content": { "mod": "tabs" } },
     { "id": "timetrack", "type": "block", "size": { "px": 76 }, "window_drag": true,
       "content": { "mod": "timetrack", "props": { "part": "bar" } } } ] }
   ```

   Or floating, on the root node (add to its `floating` list if it has one):

   ```json
   "floating": [
     { "id": "timetrack", "content": { "mod": "timetrack", "props": { "part": "float" } }, "edge": "bottom", "align": "start" }
   ]
   ```
3. Run `herdr-app check ~/.config/herdr-app/mods/timetrack`. The check does not start the tracker and writes nothing.

The chip starts the tracker. It runs `python3 track.py` from the mod folder, reads and writes
`~/.config/herdr-app/timetrack-data/`, writes the workbook, and runs `ioreg`, `lsappinfo`, `lsof` and
`pgrep`. It makes no network calls.

## Settings

Put the settings you want to change in `~/.config/herdr-app/timetrack.config.json`. They go on top of
the mod's `config.json`, so updating the mod keeps them.

```json
{ "excel_dir": "~/Documents/Hours", "excel_file": "Hours-{year}.xlsx", "sheet_language": "de",
  "work_apps": ["Code", "com.tinyspeck.slackmacgap"], "week_target_hours": 38.5 }
```

| Setting | Default | What it does |
|---|---|---|
| `excel_dir` | `~/Documents/Timesheets` | where the workbook goes |
| `excel_file` | `Timesheet-{year}.xlsx` | its name, one per year |
| `sheet_language` | `en` | `en` or `de`: sheet names, headers, weekdays |
| `work_apps` | editors, Slack, Teams, Zoom | app names or bundle ids that count when frontmost (replaces the list) |
| `idle_seconds` | `120` | no input for this long: not working |
| `gap_minutes` | `10` | shorter gaps are bridged |
| `week_target_hours` | `40` | the week's target in the popup and the Weeks sheet |
| `sample_seconds` | `30` | how often it looks |
| `excel_every_minutes` | `15` | how often the workbook is rewritten while tracking |
| `min_segment_seconds` | `60` | shorter segments are dropped |
| `keep_months` | `24` | older segment files are deleted |
| `window_title` | `false` | `true`: while a project is tracked, the Herdr window's title is `<project> - Herdr`; `Herdr` again when nothing is tracked, on Pause, and when the chip is removed. The project is the shown space when it counts, else the space of a working agent. It follows the tracker within about 40 s. |

## Customize

Without touching code:

- **Hours, apps and the workbook:** every key in the Settings table, in `timetrack.config.json`. Updates keep it.
- **Where the chip sits:** in a bar beside your tabs, or floating in any corner (`edge`, `align`).
- **Single days:** Edit in the popup, or the Start, End, Breaks and Note cells in the workbook.
- **Count only work setups:** a small mod of your own that sorts spaces into setups tells it which ones count.

If you change the code itself, `corgi update` keeps your edits: Corgi merges your version, the old release and the new
one. `corgi diff timetrack` shows what you changed, and `corgi resolve timetrack` helps when an update and your edit
touch the same lines.

## Tests

`python3 mods/timetrack/track.py --selftest`

## For mod authors

How to tell the tracker which spaces count: [PROVIDERS.md](mods/timetrack/PROVIDERS.md).

## License

MIT
