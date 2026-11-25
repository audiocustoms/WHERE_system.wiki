# Staffing demand

The demand says how many people a day needs — per shift and per position. Everything else
follows from it: the generator fills it, the board shows how far it is filled, the print
check reads it.

## Opening it

A click on a **date** of the day row opens `Staff demand` for that day.

The window shows one block per shift, and inside a block one row per position:

| Column | Meaning |
| --- | --- |
| `Position` | a `<position>` of the master data, or `not relevant` |
| `Demand` | how many people are needed |
| `Planned` | how many of them already stand in that shift, red while it stays below the demand |

- `+` adds a position to a shift, `−` removes the row.
- A row without a number is not needed and is not stored.
- `Save` writes the day and closes the window; an error keeps it open.

## Where the numbers come from

Two sources meet here:

**`Demand from the disposition`** — the demand the events of the day ask for. Every event adds the
crew of its flag (see [Disposition and flags](/audiocustoms/WHERE_system/wiki/Disposition)) to the shift that
serves it best. When the events of a day ask for something, the window offers to take it
over; the numbers become binding with `Save`.

**Typed by hand** — a row you add yourself is what the generator uses; it replaces what the
disposition would have asked for. The demand of a day is stored per day, so a later edit of
the disposition does not silently change a day that was already decided.

The badge in the top right corner of a date cell shows the demand of that day and turns red
while the plan stays below it. The footer of the board counts `Assigned` per day against
that demand.

## Copying a day onto other days

The block `Apply settings` at the bottom of the window carries the day's demand onto other
days:

- `Days` with a number and `Apply` copies it onto the next days,
- `Whole week` onto the whole week,
- `Rest of the month` onto the days that follow,
- `All days of the month` onto every day of the month.

The target days are replaced. A house whose nights differ from day to day is planned by
hand, not copied.

## Two kinds of row

**A named position** is filled only by employees of that position.

**`not relevant`** counts the employees of the shift that no named row claims. A
`<position>` row asking for 2 and a `not relevant` row asking for 1 are both filled by a
shift of three people of that position. Under such a row the window names the employee with
the fewest hours of the month who is still free that day — `Suggestion (fewest hours)`. It
is a hint, not an assignment: only `Generate duty plan` writes a cell without a click.

A row that a house binds carries its location as a small chip next to the position
(`<position> · <location>`) — the sub-department of that house is then the only one who can
fill it.

## Excluding positions from a shift

Below each shift stands `Exclude positions`: the positions that never work this shift
(a night shift without apprentices, for example). `+ exclude …` adds one, the `×` of a
chip removes it.

The list belongs to the shift and holds for every day. Such a position is neither offered
nor accepted when planning, the board marks the shift with `· Position excluded`, and
the print check reports a cell that breaks it.

## What the demand does not do

It does not name people. Who works is decided on the board or by the generator — the demand
only says how many of which position a shift needs.
