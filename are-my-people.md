# WHERE - are my people?

Employees, shifts and the duty plan.

This product holds the personnel file of the house and the plan that says who works when.
It runs on the same database and in the same tenants as the other products; it needs none
of them, and they need none of it.

## Where the pages are

| Page | Path | What it is for |
| --- | --- | --- |
| `Personal` | `/people` | the employee list and the employee mask |
| `Dienstplan` | `/people/schedule` | the duty board: employees × days |
| `Stammdaten → Personal → Abteilungen und Positionen` | `/people/lists` | departments, sub-departments, positions and locations |
| `Stammdaten → Personal → Dienstplan` | `/people/planning` | the shift catalogue, the planning rules, the holiday import |
| `Admin → Module → WHERE - are my people?` | `/admin/modules/people` | emptying a month of the module's data |

The two `Stammdaten` pages are master data: they are maintained once and used by
everything else. The two working pages are where the work happens.

## Standing alone

Installed without the core product, the application opens on the **duty plan** — the
working page of this product. An account that may not read the plan lands on the employee
list instead. Later, when `WHERE - is my stuff?` is installed as well, both work on the
same database and the same tenants: nothing is copied, nothing is entered twice.

## The order of the first setup

1. [Departments, sub-departments, positions and locations](/audiocustoms/WHERE_system/wiki/are-my-people/Master-data) —
   the words the rest of the product uses.
2. [Shifts and planning rules](/audiocustoms/WHERE_system/wiki/are-my-people/Shifts-and-rules) — what a shift is in this
   house, and the limits the plan has to keep.
3. [Holidays](/audiocustoms/WHERE_system/wiki/are-my-people/Holidays) — imported once per year, from a public source.
4. [Employees](/audiocustoms/WHERE_system/wiki/are-my-people/Employees) — the personnel file.
5. [Disposition](/audiocustoms/WHERE_system/wiki/are-my-people/Disposition) — the events of the month, imported from the
   scheduling system or typed by hand.
6. [Staffing demand](/audiocustoms/WHERE_system/wiki/are-my-people/Demand) — how many people a day needs, per shift and
   position.
7. [The duty plan](/audiocustoms/WHERE_system/wiki/are-my-people/Duty-board) — by hand or [generated](/audiocustoms/WHERE_system/wiki/are-my-people/Generator).
8. [Printing and export](/audiocustoms/WHERE_system/wiki/are-my-people/Print-and-export) — the sheet for the notice board,
   the file for the next machine, the calendar for the staff.

Steps 1 to 3 are done once. From then on a month is: import the disposition, check the
demand, generate (or plan by hand), check, print.

## What the duty plan knows about a day

The plan is not a calendar of names. Behind every cell stands the same body of rules:
rest periods, working time, days in a row, days off, Sundays, holidays, the rotation
between early and late, and the apprentice rule. They are set once in
[Shifts and planning rules](/audiocustoms/WHERE_system/wiki/are-my-people/Shifts-and-rules) and are then checked wherever
a cell is written — by a series, by the generator, and once more before the plan leaves
the house.

## Pages in this manual

- [Employees](/audiocustoms/WHERE_system/wiki/are-my-people/Employees)
- [Department, position, location](/audiocustoms/WHERE_system/wiki/are-my-people/Master-data)
- [Shifts and planning rules](/audiocustoms/WHERE_system/wiki/are-my-people/Shifts-and-rules)
- [Holidays and school holidays](/audiocustoms/WHERE_system/wiki/are-my-people/Holidays)
- [The duty plan](/audiocustoms/WHERE_system/wiki/are-my-people/Duty-board)
- [Disposition and flags](/audiocustoms/WHERE_system/wiki/are-my-people/Disposition)
- [Staffing demand](/audiocustoms/WHERE_system/wiki/are-my-people/Demand)
- [Generating a plan](/audiocustoms/WHERE_system/wiki/are-my-people/Generator)
- [Printing and export](/audiocustoms/WHERE_system/wiki/are-my-people/Print-and-export)
- [Exchanging a month](/audiocustoms/WHERE_system/wiki/are-my-people/Month-exchange)
- [Exchanging master data](/audiocustoms/WHERE_system/wiki/are-my-people/Master-data-exchange)
- [Rights and visibility](/audiocustoms/WHERE_system/wiki/are-my-people/Rights)
- [Questions and problems](/audiocustoms/WHERE_system/wiki/are-my-people/FAQ)
