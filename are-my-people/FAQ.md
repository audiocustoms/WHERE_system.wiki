# Questions and problems

## I do not see `Personal` or `Dienstplan`

The product is not installed, or the account has no right for it. `Admin → Modulverwaltung`
shows whether `WHERE - are my people?` is installed; the rights are in
`Admin → Benutzerverwaltung` (see [Rights and visibility](/audiocustoms/WHERE_system/wiki/are-my-people/Rights)).

An account that may not read the board but may read the personnel file lands on the employee
list at the start.

## The board is empty

Four possibilities, in the order worth checking:

1. **No active employees.** The board shows active people only — the `Status` switch of the
   mask decides it.
2. **`Zeige Abteilung` is set.** The button carries the choice; `alle` in its window shows
   everything again.
3. **`Ausblenden` hides the houses.** The button counts what it hides (`Ausblenden · 2`); a
   reload shows everything.
4. **The month is empty.** ◀ / ▶ or `Heute` moves to another month.

The houses come from the master data: without a `Standort` in
`Stammdaten → Personal → Abteilungen und Positionen` there is no disposition row.

## A shift cannot be written into a cell

The menu greys out what is refused, and the application answers in a sentence under the
dates. The usual reasons:

- The rotation (`Schichtwechsel nach`) keeps the employee in the other band — marked
  `· bleibt (14 Tage)`.
- The shift excludes the employee's position — marked `· Position ausgeschlossen`.
- The shift is for apprentices only (`nur Azubis`), or the employee is an apprentice and the
  shift is not theirs.
- A late shift on a Saturday or Sunday — only one with `WE` in its name may be worked there.
- The day is an imported public holiday and `Feiertagsarbeit erlaubt` is off.

## The series stops after a few days

The series keeps the planning rules and stops at the first day that breaks one; the message
names the day and the rule (`So., 22.11.2026: höchstens 6 Tage in Folge.`). Correct the day
and repeat the series for the remaining days, or write the days one by one — a single cell
placed by hand is the planner's decision.

## The generator leaves rows open

The result of `Dienstplan generieren` lists the days and the reason:

- **`no_employee`** — nobody is free or fits the rules. Often a scarcity: one more person,
  or a corrected rule, solves it.
- **`subdepartment`** — the house is bound to a sub-department and nobody of it is on staff.
  The binding is set on the location; without one every employee may work there.
- **`holiday`** — the day is a holiday and holiday work is off.

Further reasons a person is never planned:

- `nicht automatisch disponierbar` is ticked in the employee mask,
- the employee has no weekly hours and no working days (no target, no extra shift),
- the shift excludes their position.

## The print check reports an apprentice

`Auszubildende/r darf nicht allein in einer Schicht sein` — the apprentice has no colleague
who is no apprentice in the same shift. Add one, or `Trotzdem drucken` if the plan is right.

## An import is refused

`Diese Datei wurde für … bereits geschrieben` — the same content already stands in the
month. Tick `Einträge dieses Monats ersetzen` to write it again, or choose another month.

Rows that are skipped are named with their line below the summary: an unknown personnel
number, an unknown shift, a day the month does not have.

## `+/−` does not match my expectation

- `Soll` is the contract: weekly hours spread over the working days a week, over the working
  days of the shown month. Without weekly hours the column shows `—`.
- `Ist` adds the plan: shifts and free time windows with their break, vacation and sick days
  with the hours set in `Urlaub und Krankheit`.
- `+/−` counts from the day in `Stundenkonto` (`Über-/Minusstunden zählen ab`) to the end of
  the shown month.

An absence counts with its fixed hours, not with the hours of the shift it replaced.

## An employee is missing in the exported plan

The plan sheet needs a personnel number — an employee without one cannot be written back and
is named in the window instead. Give them a number in the employee mask.

## A month is wrong and should start over

`Admin → Module → WHERE - are my people?` with `Schichten zurücksetzen` or
`Dispo zurücksetzen`. The month is asked for; the result is named.

## Something in the window behaves unexpectedly

`Esc` closes every window exactly as its `Abbrechen` does — including the question that
button asks. If a window seems stuck, look for a confirmation that is waiting for an answer:
a second `Esc` answers it with "no".
