# Generating a plan

`Generate duty plan` — the green button at the right end of the toolbar — writes a whole
period of the plan in one go. It respects every rule of the settings and never overrules a
decision the planner made by hand.

## The window

**`Period`** — three ways to say which days:

- `From` and `To` (opens on the days the board shows),
- `Calendar week` and `Year`,
- `Month` and `Year`.

The line below names the resolved period and its length, so the period is visible before
anything is written.

**`Options`** — `Replace shifts that are already planned` decides whether the shift cells that
already stand in the period are rebuilt. Without it, everything written by hand stays and
only the open places are filled.

**`Result`** — after `Generate`: how many cells were written, how many stayed unchanged,
how many were replaced, how many days were checked, how many rows stayed open per day, and
which days had no readable shift in the disposition. `Done` closes the window; the board
has already read the new plan and the `Actual` hours follow.

## What it does, in order

1. **It reads the demand of each day** — what the planner stored for that day, or what the
   disposition asks for when nothing was stored. An imported month of the scheduling
   software is therefore enough to plan it.
2. **It fills the rows day by day, in rounds.** Inside a day every row gets one employee
   before any row gets a second one, so the early and the late shift of a position are
   staffed before one of them is doubled — that is the counter shift: if one employee of a
   position works late, the next one of that position works early or is off. Inside a row
   the named positions come before `not relevant`.
3. **It respects the rotation**: an employee in a running block keeps that band and is left
   for the other one, so a row that somebody else could fill does not force a switch. In the
   last days of a block it may switch, if the row cannot be staffed otherwise — the rest
   period still has to hold.
4. **It keeps the apprentice rule**: apprentices are planned after the regular employees,
   only into apprentice shifts, and only into a day that already has a colleague.
5. **An intermediate shift stands in** where the band's own shift cannot be staffed at all —
   only when it covers at least half of the row's window.
6. **It leaves out what the settings exclude**: a house with `Foreman needed` off, an
   employee with `not automatically schedulable`, a position the shift excludes, a holiday
   while holiday work is off, Sunday work while it is off, a house whose sub-department has
   nobody on staff.
7. **It writes the days off.** After the demand, every day of the period without a cell
   becomes a day off. That is the catalogue entry of the band `Day off` whose short name is
   `FT` — a fact the generator relies on: **`FT` must exist as the short name of a day-off
   entry, otherwise the generator writes no day off at all.** A Sunday or a public holiday,
   and the compensation day after a worked Sunday, take the day-off entry with the short
   name `SoFT` when one exists. They count no hours and take no demand; their number
   appears in the result.
8. **It closes the hours balance.** An employee short of their contract hours gets extra
   shifts on the days off the rules allow, chosen so that the deficit ends closest to zero.
   Extra shifts count in the band of the running block, so an extra day does not start a
   rhythm that the next planned day contradicts.

## What it leaves open

A place the generator cannot fill stays open, and the window lists the days with open
places:

```
Still open: 7 places on 4 days.
   Mon 2 Nov 2026        2 open
   Thu 5 Nov 2026        1 open
```

A gap is a report, not an error: the planner fills it by hand, which is often the right
answer for a scarce position. Why a place stayed open is usually visible on the day itself
— nobody free, nobody of the house's sub-department on staff, a holiday, or a rule that
does not allow another duty.

## What it never touches

- Cells written by hand stay, unless `Replace shifts that are already planned` is ticked — and
  even then only the worked shift cells are rebuilt.
- Sick days, vacation and time windows entered by hand are never touched, not even with `Replace
  shifts that are already planned`.- Notes under a cell stay.
- A day that already carries a cell — a day off written by hand included — is not planned
  onto: a person set aside by hand stays aside.

## After the run

The result line is the worklist: the days with gaps, the days whose disposition could not be
read. Then the plan goes through the same way as a hand-written one — correct it on the
board, and let the print check look at it before printing.
