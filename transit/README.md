# RaggieSoft Narrative Transit Timetables (`raggiesoft-narratives/transit/`)

All public transit schedules referenced in Ocean View Archives and RaggieSoft Story Crossroads novels are authored as **100% plain-text `route.json` + standard RFC-4180 `.csv` files** (never binary `.xlsx` workbooks) inside:

```text
raggiesoft-narratives/transit/<agency-slug>/<route-slug>/
  route.json               # Agency, route number/title, badge color, LED headsigns, & rider notes
  weekdays-outbound.csv    # Pure standard CSV (opens cleanly in Excel, Apple Numbers, or VS Code)
  weekdays-inbound.csv
  saturdays-outbound.csv
  saturdays-inbound.csv
  sundays-outbound.csv
  sundays-inbound.csv
```

## Authoring Rules

1. **Standard CSV Grid Files (`.csv`)**:
   - **Row 1** holds human-readable column headers: `Route,Destination,<Stop 1>,<Stop 2>,...`.
   - Prefix combined **Timepoint + Transfer Hub** columns with `(T...)` — for example, `(T1) Mt. Eldridge Transit Center`, `(T4) Eldridge Valley Mall`, `(T6) East Point Park & Ride`. Book Reader automatically highlights `(T)` columns as Timed Transfer Hubs.
   - Use standard 12-hour clock strings (`6:35 AM`, `12:15 PM`) and an em-dash (`—`) for stops skipped by short-turn or partial-line trips. Book Reader automatically styles **PM** departures in **bold** and AM departures in regular weight, matching authentic printed agency pocket schedules.
   - Keep zero `#` comment lines inside `.csv` files so double-clicking any `.csv` opens and saves cleanly in Excel or Apple Numbers.

2. **Attaching a Pocket Schedule to a Novel Chapter (`pXXX.md`)**:
   - Add `transit:` in YAML frontmatter (single string or YAML list), optionally specifying the initial tab (`direction` and `service`), a highlighted departure time (`trip`), and a scene caption separated by `|`:
     ```yaml
     transit:
       - "emta/route-348|inbound|weekdays|6:35 AM|Rebecca & Preston's 6:35 AM Commute to Mt. Eldridge Metro"
     ```
   - Or embed an inline Pocket Schedule Ticket Card anywhere in Markdown prose:
     ```markdown
     [schedule:emta/route-348 direction="inbound" service="weekdays" trip="6:35 AM" label="Rebecca & Preston's 6:35 AM Commute"]
     ```

3. **Offline & Multi-Platform Compilation (`paige.php` & `compile_ebooks.php`)**:
   - `paige.php` compiles every route folder into `raggiesoft-assets/raggiesoft-books/json/transit/<agency>/<route>.json` (`+ index.json`) AND embeds referenced schedules directly inside each book's `toc.json` (and `<slug>-package.7z`) so **RaggieSoft Book Reader** renders full interactive Pocket Timetables 100% offline across `https://books.raggiesoft.com`, Windows `BookReader.exe`, and macOS/iOS/iPadOS/visionOS `RaggieSoftApps`, while `lump_narratives.php` / `compile_ebooks.php` formats clean printable schedule tables in `.epub` and `.pdf` editions.
