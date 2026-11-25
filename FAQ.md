# Questions and problems

## I do not see `Staff` or `Duty plan`

The product is not installed, or the account has no right for it. `Admin → Module management`
shows whether `WHERE - are my people?` is installed; the rights are in
`Admin → User management` (see [Rights and visibility](/audiocustoms/WHERE_system/wiki/Rights)).

An account that may not read the board but may read the personnel file lands on the employee
list at the start.

## The board is empty

Four possibilities, in the order worth checking:

1. **No active employees.** The board shows active people only — the `Status` switch of the
   mask decides it.
2. **`Show department` is set.** The button carries the choice; `all` in its window shows
   everything again.
3. **`Hide` hides the houses.** The button counts what it hides (`Hide · 2`); a
   reload shows everything.
4. **The month is empty.** ◀ / ▶ or `Today` moves to another month.

The houses come from the master data: without a `Location` in
`Master data → Staff → Departments and positions` there is no disposition row.

## A shift cannot be written into a cell

The menu greys out what is refused, and the application answers in a sentence under the
dates. The usual reasons:

- The rotation (`Shift change after`) keeps the employee in the other band — marked
  `· stays (14 days)`.
- The shift excludes the employee's position — marked `· Position excluded`.
- The shift is marked `apprentices only`, or the employee is an apprentice and the shift is
  not theirs.
- A late shift on a Saturday or Sunday — only one with `WE` in its name may be worked there.
- The day is an imported public holiday and `Work on public holidays allowed` is off.

## The series stops after a few days

The series keeps the planning rules and stops at the first day that breaks one; the message
names the day and the rule (`Sun 22 Nov 2026: at most 6 days in a row.`). Correct the day
and repeat the series for the remaining days, or write the days one by one — a single cell
placed by hand is the planner's decision.

## The generator leaves rows open

The result of `Generate duty plan` names how many places stayed open and on which days
(`Still open: 7 places on 4 days.`). Why a place stayed open is usually visible on the day
itself:

- **Nobody free.** Everybody is planned, or the rules do not allow another duty — often a
  scarcity: one more person, or a corrected rule, solves it.
- **Nobody of the sub-department.** The house is bound to a sub-department and nobody of it
  is on staff. The binding is set on the location; without one every employee may work there.
- **A public holiday.** The day is a holiday and holiday work is off.

Further reasons a person is never planned:

- `not automatically schedulable` is ticked in the employee mask,
- the employee has no weekly hours and no working days (no target, no extra shift),
- the shift excludes their position.

## The print check reports an apprentice

`an apprentice must not be alone in a shift` — the apprentice has no colleague
who is no apprentice in the same shift. Add one, or `Print anyway` if the plan is right.

## An import is refused

`This file was already written for this month — repeat only with “Replace entries of this
month”` — the same content already stands in the month. Tick `Replace entries of this month`
to write it again, or choose another month.

Rows that are skipped are named with their line below the summary, in German (the server
writes them): an unknown personnel number, an unknown shift, a day the month does not have.

## `+/−` does not match my expectation

- `Target` is the contract: weekly hours spread over the working days a week, over the working
  days of the shown month. Without weekly hours the column shows `—`.
- `Actual` adds the plan: shifts and time windows entered by hand with their break, vacation
  and sick days with the hours set in `Vacation and sickness`.
- `+/−` counts from the day in `Hours account` (`Plus/minus hours count from`) to the end of
  the shown month.

An absence counts with its fixed hours, not with the hours of the shift it replaced.

## An employee is missing in the exported plan

The plan sheet needs a personnel number — an employee without one cannot be written back and
is named in the window instead. Give them a number in the employee mask.

## A month is wrong and should start over

`Admin → Modules → WHERE - are my people?` with `Reset shifts` or
`Reset disposition`. The month is asked for; the result is named.

## Something in the window behaves unexpectedly

`Esc` closes every window exactly as its `Cancel` does — including the question that
button asks. If a window seems stuck, look for a confirmation that is waiting for an answer:
a second `Esc` answers it with "no".
