# Staffing demand

The demand says how many people a day needs — per shift and per position. Everything else
follows from it: the generator fills it, the board shows how far it is filled, the print
check reads it.

## Opening it

A click on a **date** of the day row opens `Personalbedarf` for that day.

The window shows one block per shift, and inside a block one row per position:

| Column | Meaning |
| --- | --- |
| `Position` | the job (`Meister`, `Oberbeleuchter`, `Beleuchter`) or `nicht relevant` |
| `Bedarf` | how many people are needed |
| `Geplant` | how many of them already stand in that shift, red while it stays below the demand |

- `+` adds a position to a shift, `−` removes the row.
- A row without a number is not needed and is not stored.
- `Speichern` writes the day and closes the window; an error keeps it open.

## Where the numbers come from

Two sources meet here:

**`Bedarf aus der Dispo`** — the demand the events of the day ask for. Every event adds the
crew of its flag (see [Disposition and flags](/audiocustoms/WHERE_system/wiki/are-my-people/Disposition)) to the shift that
serves it best. When the events of a day ask for something, the window offers to take it
over; the numbers become binding with `Speichern`.

**Typed by hand** — a row you add yourself is what the generator uses; it replaces what the
disposition would have asked for. The demand of a day is stored per day, so a later edit of
the disposition does not silently change a day that was already decided.

The badge in the top right corner of a date cell shows the demand of that day and turns red
while the plan stays below it. The footer of the board counts `Eingeteilt` per day against
that demand.

## Copying a day onto other days

The block `Einstellungen übertragen` at the bottom of the window:

- `Tage` with a number and `Übertragen` copies the day onto the next days,
- `Ganze Woche` onto the whole week,
- `Rest des Monats` onto the days that follow,
- `Alle Tage des Monats` onto every day of the month.

The target days are replaced. A house whose nights differ from day to day is planned by
hand, not copied.

## Two kinds of row

**A named position** is filled only by employees of that position.

**`nicht relevant`** counts the employees of the shift that no named row claims. With
`1 Meister` and `1 nicht relevant`, a shift of two Meister and one Beleuchter fills both
rows. Under such a row the window names the employee with the fewest hours of the month who
is still free that day — `Vorschlag (wenigste Stunden)`. It is a hint, not an assignment:
only `Dienstplan generieren` writes a cell without a click.

A row that a house binds carries its location as a small chip next to the position
(`Meister · Podium`) — the sub-department of that house is then the only one who can fill
it.

## Excluding positions from a shift

Below each shift stands `Positionen ausschließen`: the positions that never work this shift
(a night shift without apprentices, for example). `+ ausschließen …` adds one, the `×` of a
chip removes it.

The list belongs to the shift and holds for every day. Such a position is neither offered
nor accepted when planning, the board marks the shift with `· Position ausgeschlossen`, and
the print check reports a cell that breaks it.

## What the demand does not do

It does not name people. Who works is decided on the board or by the generator — the demand
only says how many of which position a shift needs.
