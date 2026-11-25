# Printing and export

The plan leaves the house in three ways: on paper for the notice board, as a file for
another machine, and as a calendar for the staff. All three are in the toolbar of the board.

## The rule check before printing

`Drucken` first checks the month. Every cell is read the way the series check reads it —
rest periods, working time, days in a row, days off, Sundays, holidays, the apprentice
rule, excluded positions — and every cell that breaks a rule is listed in `Regelprüfung`
with its day and its reason.

The window offers `Abbrechen` and `Trotzdem drucken`. `Abbrechen` goes back to the board,
`Trotzdem drucken` goes on to the print window. A clean plan goes straight there.

The apprentice rule shows up only here: writing a cell does not refuse it, because the
planner writes the apprentice's days before the rest of the plan.

## The sheet

`Dienstplan drucken` prints **one month** — the month of the board — and asks for the paper
only: `DIN A3 quer` by default, also `A3 hoch`, `A4 quer` and `A4 hoch`.

The window shows the pages as a preview with the paper, and hands them to the print dialog
of the system, where printer, copies, duplex and margins are chosen. Only the sheets reach
the printer, not the board.

**A page carries one week and begins on Monday.** The first page starts on the 1st of the
month and ends with the Sunday of that week (a month whose 1st is a Sunday starts with that
single day); the following pages run Monday to Sunday; the last one as far as the month
goes. A month becomes three to six sheets.

Every page is built the same way:

1. the row of the dates with the **disposition of every location** below it — the location
   in the first column, each event with its time in bold and its title; an event with a long
   title wraps to a second line rather than disappearing,
2. an empty row,
3. the row of the dates again, with the columns `Soll` | `Ist` | `+/-`,
4. the **staff in the order of the board** — a thick line wherever the position changes, so
   `Meister`, `Stellwerker` and `Oberbeleuchter` stand apart. Each row carries the name and
   the hours, and below them `Position · Abteilung · Unterabteilung`; the name column carries
   the tint of the sub-department (or of the department when it has none),
5. the footer with the legend of the shifts and the page number.

A day cell carries the short name and the time of the shift (`F - 08:00–15:30`,
`07:30–16:00` for a free time window, `Krank` without a time), the colour of the shift
behind it and — on a second line — the note of the cell. The disposition block shrinks its
font on a full calendar, but never takes more than 40 % of the sheet: the staff always fits.

## Exporting a month

`Import / Export` left of `Drucken` has an `Export` block. Choose `Monat` and `Jahr` at the
top, then the scope:

| Scope | Content |
| --- | --- |
| `Wie Druckansicht` | the printed sheet itself — disposition, staff, hours, notes, colours |
| `Nur Dispo inkl. Standorte` | the events of the month, one row per event |
| `Nur Dienste` | the plan of the month, one row per cell |

and the format: `CSV`, `XLSX` or `PDF`.

- **CSV** is `;`-separated with a decimal comma and UTF-8 with BOM — what a German Excel
  expects. Two-line cells stay quoted.
- **XLSX** carries the look of the sheet: the grey head, the tinted shift cells, the tinted
  name column, `frei` in grey, the bold time of an event, the borders, the thick line
  between two positions, the row heights and column widths of the paper, and the page set up
  for the same paper.
- **PDF** is the printed sheet itself, one page per week, with the same tints.

The scopes are the same files that can be imported again — see
[Exchanging a month](/audiocustoms/WHERE_system/wiki/are-my-people/Month-exchange).

## Sending the plan to the staff

Under the import block sits `ICS` with `Persönlicher Dienstplan senden`. It lists the people
of the view that carry an e-mail address; a checkmark chooses them, `Senden` mails each one
their own calendar of the month.

- One event per shift, with the real times (a shift that ends before it starts runs past
  midnight); a free day is a whole day.
- Sending the same month again corrects the entries instead of doubling them.
- The mail goes from the e-mail account of the signed-in user. Without a configured account
  the window says `Für diesen Benutzer ist kein eMail-Konto eingerichtet.`
- Who gets nothing is named with the reason — no address, no shift in the period, or what
  the mail server answered.
