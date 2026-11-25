# Generating a plan

`Dienstplan generieren` — the green button at the right end of the toolbar — writes a whole
period of the plan in one go. It respects every rule of the settings and never overrules a
decision the planner made by hand.

## The window

**`Zeitraum`** — three ways to say which days:

- `Von` and `Bis` (opens on the days the board shows),
- `Kalenderwoche` and `Jahr`,
- `Monat` and `Jahr`.

The line below names the resolved period and its length, so the period is visible before
anything is written.

**`Optionen`** — `Bereits geplante Schichten ersetzen` decides whether the shift cells that
already stand in the period are rebuilt. Without it, everything written by hand stays and
only the open places are filled.

**`Ergebnis`** — after `Generieren`: how many cells were written, how many stayed unchanged,
how many were replaced, how many days were checked, how many rows stayed open per day, and
which days had no readable shift in the disposition. `Fertig` closes the window; the board
has already read the new plan and the `Ist` hours follow.

## What it does, in order

1. **It reads the demand of each day** — what the planner stored for that day, or what the
   disposition asks for when nothing was stored. An imported PeM month is therefore enough
   to plan it.
2. **It fills the rows day by day, in rounds.** Inside a day every row gets one employee
   before any row gets a second one, so the early and the late shift of a position are
   staffed before one of them is doubled — that is the counter shift: if one Oberbeleuchter
   works late, the other works early or is off. Inside a row the named positions come before
   `nicht relevant`.
3. **It respects the rotation**: an employee in a running block keeps that band and is left
   for the other one, so a row that somebody else could fill does not force a switch. In the
   last days of a block it may switch, if the row cannot be staffed otherwise — the rest
   period still has to hold.
4. **It keeps the apprentice rule**: apprentices are planned after the regular employees,
   only into apprentice shifts, and only into a day that already has a colleague.
5. **A Zwischenschicht stands in** where the band's own shift cannot be staffed at all —
   only when it covers at least half of the row's window.
6. **It leaves out what the settings exclude**: a house with `Meister benötigt` off, an
   employee with `nicht automatisch disponierbar`, a position the shift excludes, a holiday
   while holiday work is off, Sunday work while it is off, a house whose sub-department has
   nobody on staff.
7. **It writes the free days.** After the demand, every day of the period without a cell
   becomes a free day (`FT`) — Sundays and public holidays, and the compensation day after a
   worked Sunday, as `SoFT`. They count no hours and take no demand; their number appears in
   the result.
8. **It closes the hours balance.** An employee short of their contract hours gets extra
   shifts on free days the rules allow, chosen so that the deficit ends closest to zero.
   Extra shifts count in the band of the running block, so an extra day does not start a
   rhythm that the next planned day contradicts.

## What it leaves open

A place the generator cannot fill is a **gap**, and the window lists it per day with its
reason:

| Reason | Meaning |
| --- | --- |
| `no_employee` | nobody is free or fits the rules |
| `subdepartment` | nobody of the house's sub-department is on staff |
| `holiday` | the day is a holiday and holiday work is off |

A gap is a report, not an error: the planner fills it by hand, which is often the right
answer for a scarce position.

## What it never touches

- Cells written by hand stay, unless `Bereits geplante Schichten ersetzen` is ticked — and
  even then only the worked shift cells are rebuilt.
- Sick days, vacation and free time windows are never touched, not even with `ersetzen`.
- Notes under a cell stay.
- A day that already carries a cell — a free day written by hand included — is not planned
  onto: a person set aside by hand stays aside.

## After the run

The result line is the worklist: the days with gaps, the days whose disposition could not be
read. Then the plan goes through the same way as a hand-written one — correct it on the
board, and let the print check look at it before printing.
