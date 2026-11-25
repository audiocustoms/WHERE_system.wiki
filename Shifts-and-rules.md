# Shifts and planning rules

`Master data → Staff → Duty plan` (`/people/planning`) is the engine of the planning:
the shifts this house works, and the limits any plan has to keep.

The page carries the shift catalogue on top; below it stand the blocks `Rest and working
time`, `Breaks`, `Planning`, `Hours account`, `Week and absences`,
`Vacation and sickness` and `Public and school holidays`. The order of the catalogue and
the rules are changed by the administration only.

## The shift catalogue

`New shift` opens the form. A shift carries:

| Field | Meaning |
| --- | --- |
| `Name` | the label of the shift |
| `Short name` | the short code on the board and on the sheet |
| `From (24 h)`, `To (24 h)` | the window; an end before the start runs past midnight |
| `Break (min)` | the break inside the shift |
| `Kind` | `Early`, `Late`, `Intermediate` or `Day off` |
| `Department` | the department the shift belongs to, or `—` for every dispatcher |
| `Colour` | the colour of the cell on the board and on the sheet |
| `apprentices only` | only apprentices may be planned into this shift |
| `active` | inactive shifts are not offered for planning |

Times are typed the way one speaks them: `8`, `830` and `8.30` become `08:00` and `08:30`
when the field is left. Anything unreadable is refused before saving, and a break must be
shorter than the shift.

**`Kind` — the band.** `Early` and `Late` are the two halves of the day and the basis of the
rotation. `Intermediate` marks the intermediate shifts: an emergency means for days where
neither half fits, never a target of the derived demand. `Day off` closes the times and the
break — that entry is not a shift but a day off: it counts 0 hours, takes no demand, ends a
run of working days and starts the rest rules again. The generator writes such a day into
every day that has no cell, and it needs the entry for that; see
[Generating a plan](/audiocustoms/WHERE_system/wiki/Generator).

**Weekend.** Saturday and Sunday take no regular late shift. A late shift may be worked
there only when its name or its short name carries the marker `WE`. Early shifts and
intermediate shifts are free.

**Apprentices.** A shift with `apprentices only` accepts apprentices only; writing anybody else
into it is refused. The other way round stays open: an apprentice may work a regular shift
as well — which is why the planner can write the apprentice's days by hand before the
generator fills the rest.

How many people a day needs is **not** part of a shift — that is asked of the day, see
[Staffing demand](/audiocustoms/WHERE_system/wiki/Demand).

## Rest and working time

| Setting | Default | What it decides |
| --- | --- | --- |
| `Rest between two shifts` | 11 h | rest between the end of one duty and the start of the next |
| `Maximum working time per day` | 10 h | a single duty longer than this is refused |
| `Maximum working time per week` | 48 h | the sum of a calendar week |
| `Max. work days in a row` | 6 | the longest run without a day off |
| `Min. work days in a row` | 1 | the fewest days of a block before a day off — a wish of the generator, not a refusal |
| `Shift change after` | 14 days | how long an employee stays in one band before the other one becomes a choice |
| `days off per week` | 1 | the days off a week has to keep |

**The rotation.** The first worked day of a band starts a block; for the set number of days
the other band is no choice for that employee. The board greys such a shift out and marks it
with `· stays (14 days)`; the generator leaves the row open instead of switching the person
and reports it as a gap. A day off does not end a block, an intermediate shift neither
starts nor ends one.

## Breaks

| Setting | Default |
| --- | --- |
| `Break after working time` | 6 h |
| `Length of the break` | 30 min |
| `long break after working time` | 9 h |
| `Length of the long break` | 60 min |

## Planning

`Planning horizon` is a number plus `Weeks` or `Months` — how far ahead the generator
looks. With months the period starts on the 1st.

## Hours account

`Plus/minus hours count from` sets the day the balance of the `+/−` column starts. Without
a date it is 1 January. The balance runs from that day to the end of the shown month.

## Week and absences

| Switch | Default | What it decides |
| --- | --- | --- |
| `Sunday work allowed` | no | without it a Sunday shift is refused wherever it is written |
| `Compensation` | no | a worked Sunday is compensated on another weekday |
| `24 + 11 hours rest` | yes | after a worked Sunday a whole day stays free, and the duty after it may only start after the ordinary rest as well |
| `Six-day week: a whole weekend off (Sat + Sun) every six weeks` | yes | with six working days a week every sixth weekend stays free |
| `Apprentice never alone in a shift` | yes | an apprentice always needs a colleague who is no apprentice, in the same shift |
| `Work on public holidays allowed` | no | without it a shift on an imported public holiday is refused |
| `Consider vacation and absences` | yes | the plan respects vacation and sick days |

The two Sunday switches are stored as "off" while `Sunday work allowed` is off.

**The apprentice rule** is not checked when a cell is written — the planner often sets the
apprentice's days first. It is what the **print check** asks before the plan leaves the
house, and the window then offers `Print anyway`. The generator keeps the rule by
itself: it plans apprentices only into apprentice shifts, and never alone.

## Vacation and sickness

`1 vacation day equals` and `1 sick day equals` are the hours an absence costs
and adds to the `Actual` time of the month (default 8,00 h each). `Vacation colour` and
`Sick colour` colour those cells on the board and on the sheet.

## Public and school holidays

See [Holidays and school holidays](/audiocustoms/WHERE_system/wiki/Holidays) — three import switches, a
`Federal state`, `Check and load`, two display switches and two colours.

## Where the rules apply

- A **series** of days (`Days in a row`) stops at the first day that breaks a rule, and the
  board says which one: `6 of 7 days entered — Sun 22 Nov 2026: at most 6 days in a row.`
- The **generator** never writes a cell that breaks one and reports what stayed open.
- The **print check** reads the whole month — including the days before and after it — and
  lists every cell that breaks a rule.

A single cell placed by hand is the planner's decision: it is written, and the check before
printing is where it shows up.
