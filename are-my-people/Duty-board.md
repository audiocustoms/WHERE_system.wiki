# The duty plan

`Dienstplan` in the sidebar opens the board (`/people/schedule`): the active employees as
rows, the days of a month as columns. It is where the month is planned, corrected and
checked.

## The toolbar

`◀` / `Heute` / `▶` move one month back, to the current month, one month forward. The board
always shows **one month**.

- **The day row** under the toolbar carries a button per day. A click jumps the board to
  that day and scrolls so the day sits directly next to the names — the days that follow
  stay visible.
- `Springe zu` opens a calendar for the shown month; `‹ ›` page through the months. A click
  on a day jumps to its month. Today and the days of the period are marked.
- `Zeige Abteilung` narrows the board to one department: the houses of that department,
  their disposition, their demand and the employees of that department. The button then
  carries the choice (`Zeige Abteilung · Beleuchtung`); a reload starts at `alle`. It can
  only take away, never add — what a group may not see stays hidden.
- `Ausblenden` hides single locations of the moment: a window lists every location the
  account may see, all ticked. Unticking one hides its row at once and the button counts
  (`Ausblenden · 2`). It is a view of the work only — a reload shows everything again, and
  print, PDF, XLSX and CSV are always complete.
- `Sticky | Scroll` decides whether the disposition rows stay under the dates while the
  staff scrolls (`Sticky`) or scroll with it (`Scroll`). The choice is remembered.
- `Import / Export`, `Drucken` and `Dienstplan generieren` sit on the right — see
  [Exchanging a month](/audiocustoms/WHERE_system/wiki/are-my-people/Month-exchange),
  [Printing and export](/audiocustoms/WHERE_system/wiki/are-my-people/Print-and-export) and
  [Generating a plan](/audiocustoms/WHERE_system/wiki/are-my-people/Generator).

## The legend

Above the board, one line per shift with its short name, its name, its time and its colour,
followed by `Krank`, `Urlaub`, `freie Zeit`, `Feiertag` and `Ferien` in their colours. It
follows `Zeige Abteilung`: it lists the shifts of that department and those that belong to
none.

## The rows

**Employees.** One row per active employee. In front of the name stands the hours account
in three columns — `Soll`, `Ist` and `+/−` — and below the name stands the position.

- `Soll` — the contract hours of the month: the weekly hours spread over the working days a
  week, counted over the working days of the shown month. Employees without weekly hours
  show `—`.
- `Ist` — what the plan of the month adds up: every shift with its window minus its break,
  every free time window the same way, every vacation and sick day with the hours set in the
  rules.
- `+/−` — the difference `Ist − Soll` from the start of the hours account
  (`Über-/Minusstunden zählen ab`) to the shown month.

A line under the name names the three values once (`Sollzeit des Monats`,
`Ist-Zeit laut Dienstplan`, `Über- oder Minusstunden seit Jahresbeginn`).

**The order of the rows** is arranged by hand: the name cell is a handle. Dragging a row
onto another puts the employee in front of it or behind it — the half of the row the pointer
is in decides. The order is saved at once and is the order of the printed sheet and of the
exported files. Until the first drag the board sorts by the position order of the master
data, then by last name.

**Colours.** The name column of a row is tinted with the colour of the employee's
sub-department — or of their department when the sub-department has none. A location tints
its disposition row in the same way.

**Rows of their own** — besides the houses of the master data the board carries disposition
rows with a typed name (`Technik`, `Bühne links`). `+` beside `Sticky | Scroll` adds one at
the end; the name is edited in place, `⚙` opens its settings, `−` removes the row with its
events. Such a row behaves like a house in everything: it takes events, it has
`Meister benötigt` and the staffing of every flag, and its events reach the demand and the
generator. It belongs to no department, so every dispatcher sees it. Two typed rows may
carry the same name; a house may not.

## A cell

A click on a cell opens its menu: every maintained shift with short name, name, time and
net hours, plus `Freie Eingabe …`, `Krank (K)`, `Urlaub (U)`, and `nicht eingeteilt` to
clear the cell. The header of the menu names the day and the employee and stays on top while
a long list scrolls.

After choosing, the cell shows `<Kürzel> - <Beginn>–<Ende>` (for example `F - 08:00–15:30`),
`08:00–14:00` for a free time, `Krank (K)`, `Urlaub (U)` or `—` for nothing. A change saves
immediately; if the application refuses, the cell goes back.

A shift the rotation forbids is greyed out in the menu and marked `· bleibt (14 Tage)`; a
shift that excludes the employee's position is marked `· Position ausgeschlossen`.

**Under the shift sits the note of the cell** — one free line per filled cell, up to 200
characters (`Tausch mit Kollegen`, `fährt den Bus`, `Einweisung`). It is saved when the
field is left or with `Enter`, it stays with the day when the shift changes and it goes away
with the cell. The generator never overwrites a note.

**Tage in Folge.** Choosing a shift — or finishing `Freie Eingabe …` — asks
`Wie viele Tage in Folge?` with a live preview of the range. `1` writes the one day; `2` to
`366` write the same shift or the same time window onto that many days in a row and replace
what stood there. The series stops at the first day that breaks a planning rule and names
day and rule. `Krank (K)`, `Urlaub (U)` and clearing always write a single day.

**Freie Eingabe …** asks `Von (24 h)`, `Bis (24 h)` and `Pause (Min.)` for that day, shows
the net hours and refuses unreadable times, an empty window and a break that is not shorter
than it. An end before the start runs past midnight. The cell then counts as work in `Ist`
and in the day's `Eingeteilt`.

One entry per employee and day: writing again replaces the cell, clearing deletes it.

## The footer

`Eingeteilt` counts, per day, how many employees are in a shift or a free time window — sick
and vacation do not count. Sundays are highlighted.

## Messages

A stop of a series and a refusal of the application appear under the dates and clear
themselves after ten seconds, so the board keeps its height.

## The next month

The usual run of a month:

1. import the disposition ([Disposition](/audiocustoms/WHERE_system/wiki/are-my-people/Disposition)),
2. look at the demand of the days ([Staffing demand](/audiocustoms/WHERE_system/wiki/are-my-people/Demand)),
3. generate ([Generating a plan](/audiocustoms/WHERE_system/wiki/are-my-people/Generator)) or plan by hand,
4. correct on the board,
5. print or export ([Printing and export](/audiocustoms/WHERE_system/wiki/are-my-people/Print-and-export)).
