# Department, position, location

`Master data → Staff → Departments and positions` (`/people/lists`) maintains the words
the rest of the product uses — as four lists side by side: `Departments`,
`Sub-departments`, `Locations` and `Positions`. The page uses the whole window and lays
the four lists out as cards.

- **`Departments`** — the big blocks of the house: `Beleuchtung`, `Ton`, `Bühne`.
- **`Sub-departments`** — the subdivision inside a department: `Beleuchtung → Podium`,
  `Beleuchtung → Großes Haus`.
- **`Positions`** — the job: `Meister`, `Stellwerker`, `Oberbeleuchter`, `Beleuchter`.
- **`Locations`** — the houses of the disposition: `Großes Haus`, `Podium`, `Podium.bar`,
  `Oberes Foyer`.

## What depends on what

**A sub-department belongs to a department.** Each row of `Sub-departments` carries a
small selector over the maintained departments. The `Sub-department` field of the
employee mask only offers the sub-departments of the department chosen beside it, so a
person never ends up in a department they are not in.

**A location belongs to the sub-department that works there.** Each row of `Locations`
carries a selector with `— all sub-departments —` or one of them. The bindings of the
theatre look like this: `Podium → Podium`, `Oberes Foyer → Großes Haus`. The generator
only plans employees **of that sub-department** into the demand of the house; the
department above it does not count. Without a binding every employee may work there. A
person without a sub-department is planned by hand only.

**The employee's department decides what a dispatcher sees** — see
[Rights and visibility](/audiocustoms/WHERE_system/wiki/Rights).

## Maintaining a list

- **Create** — the field at the end of the card appends a new entry. New entries are
  appended at the end.
- **Rename** — a click on the name. The new name follows into the personnel file at once:
  every employee, location or sub-department that carried the old label gets the new one. A
  renamed department also renames its sub-departments.
- **Delete** — the `×` of a row. Deleting leaves the employees unchanged: the label stays
  in their record, but it is no longer offered in the masks. A deleted location takes its
  disposition entries of the month with it.
- **Order** — the arrows `↑` and `↓` move a row. The order is the order of the selections
  in the masks and the order of the rows on the duty board.
- **Colour** — every entry has a colour. A click on the square opens the colour picker; an
  empty colour shows a struck-through square. The colour of a sub-department (or, if it has
  none, of the department) tints the name column of those employees on the board and on the
  printed sheet; the colour of a location tints its disposition row. The colours of
  positions are master data without a use yet.

A name may occur only once per list, regardless of upper and lower case, and may have at
most 100 characters.

## Settings of a location

A click on the **name of a location row** on the duty board — or on `⚙` of a row that the
board typed itself — opens its `Settings`. There:

**`Foreman needed`** — on by default. Cleared, the house is run without a foreman:
neither the demand derived from the disposition nor the generator plans the position
`Meister` there, and a demand row that was entered by hand is dropped instead of becoming
a gap.

**The flags of that house** — which crew a `Vst` (performance), `Probe` (rehearsal) or
`TE` (technical set-up) needs **in this location**. Every flag carries one row per
position and the number of people: `Meister 1`, `Oberbeleuchter 1`, `Beleuchter 2`. `*`
stands for "any position" and reads `not relevant` in the mask. `Presets` creates the
flags of the theatre's legend with their default numbers for every location; `New` and
`Delete` maintain the code itself (1–20 characters, unique regardless of case) and the
name behind it (`Vst` → `Vorstellung`).

A house that has no rows for a flag shows up in the demand of the day as
`flag without staffing`, so an empty house is named instead of staying silent.

The full picture: [Disposition and flags](/audiocustoms/WHERE_system/wiki/Disposition).

## Who may do what

Reading the lists is open to everybody who may read the personnel file or the duty plan.
Creating needs `Personaldispo anlegen` (create scheduling), changing and deleting
`Personaldispo editieren` (edit scheduling); the administration may always do everything.
A group that may only read sees the lists without buttons and without `Import / Export`.

The names of the rights stay German in the English interface as well: they are entries of
the rights tree and name the area they belong to.
