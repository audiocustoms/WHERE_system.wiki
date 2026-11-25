# Rights and visibility

Who may see and change what is decided in the user administration — and, inside the
personnel area, in two separate department scopes.

## The rights of the module

They are given in `Admin → User management`, on the groups of an account
(`Settings: group rights`). The names of the rights are entries of the rights tree and stay
German in the English interface; the English meaning stands beside them:

| Right | What it opens |
| --- | --- |
| `Personal lesen` (read staff) | the employee list, the employee mask (without personal data) |
| `Personal editieren` (edit staff) | creating, changing and deleting employees, writing a cell of the plan, the import |
| personal data | birth date, place of birth, address, social security and tax number |
| `Personaldispo lesen` (read scheduling) | the duty board, the master-data lists, the calendars |
| `Personaldispo anlegen` (create scheduling) | new shifts, new list entries |
| `Personaldispo editieren` (edit scheduling) | changing and deleting them, the disposition, the generator |
| `Administrative Einstellungen` | everything — the administration is never restricted |

An account without the read right of the board lands on the employee list when the product
starts.

## The department scopes

`Settings: group rights` carries **two** blocks `Departments`, one for `Personal` and
one for `Personal-Disposition`. Each one has `+ Add department` with `all` and the
departments of the master data.

Why two: the personnel file and the plan are different work. A department head may maintain
their staff without seeing the whole plan, and a dispatcher may plan without opening
personnel files.

- **No entry means no restriction** for that area.
- Several groups of an account are united — a group without an entry does not widen the
  scope of another one.
- A changed group takes effect without a new sign-in.
- An employee without a department belongs to no scope at all: such a person is maintained
  and planned by hand only.

**`Personal`** — the employee list shows the staff of these departments; opening, changing
or deleting somebody outside them is refused, and a new employee may not be put into a
department outside the scope.

**`Personal-Disposition`** — the board shows only the cells of these departments, and only
the employees in them can be planned. The shift catalogue follows the same line: a
dispatcher sees and plans the shifts that belong to their departments and those that belong
to none. The houses of the board follow their sub-departments: a location belongs to the
department of the sub-department that works there, and a location without a sub-department
belongs to nobody, so a restricted dispatcher does not see it. The generator plans only
these people and only these shifts, `Replace shifts that are already planned` clears only
their month, and a reset clears only their month.

Master data — departments, positions, locations, flags and the rules of the planning — stay
reachable for a dispatcher: they are the tool of the disposition. The order of the shifts and
the rules themselves stay with the administration.

## What a read-only account sees

A group that may only read sees the pages, the masks and the panels — without the buttons
that change something, without `Import / Export`, without `Generate duty plan` and
without `Print`'s corrections. The board itself stays readable.

## Emptying a month

`Admin → Modules → WHERE - are my people?` (`/admin/modules/people`) carries two resets. Each
one first asks for the month:

| Option | What it removes |
| --- | --- |
| `Reset shifts` | every shift, every time window entered by hand and every vacation of that month — the days off included. Sick days stay: they are a record of the personnel file, not a part of the plan |
| `Reset disposition` | every event of that month |

The page names the result (`12 shifts removed in November 2026.`). A month without
events takes the same disposition file again afterwards, so a corrected import needs no
extra step.

Both are for the administration only.
