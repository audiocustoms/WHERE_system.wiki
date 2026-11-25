# Shifts and planning rules

`Stammdaten → Personal → Dienstplan` (`/people/planning`) is the engine of the planning:
the shifts this house works, and the limits any plan has to keep.

The page carries the shift catalogue on top; below it stand the blocks `Ruhezeit und
Arbeitszeit`, `Pausen`, `Planung`, `Stundenkonto`, `Woche und Abwesenheiten`,
`Urlaub und Krankheit` and `Feiertage und Ferien`. The order of the catalogue and the rules
are changed by the administration only.

## The shift catalogue

`Neue Schicht` opens the form. A shift carries:

| Field | Meaning |
| --- | --- |
| `Name` | the label of the shift (`Frühschicht`, `Spätschicht`) |
| `Kürzel` | the short code on the board and on the paper (`F`, `S-WE`, `FT`) |
| `Von (24 h)`, `Bis (24 h)` | the window; an end before the start runs past midnight |
| `Pause (Min.)` | the break inside the shift |
| `Art` | `früh`, `spät`, `zwischen` or `Freier Tag` |
| `Abteilung` | the department the shift belongs to, or `—` for every dispatcher |
| `Farbe` | the colour of the cell on the board and on the sheet |
| `nur Azubis` | only apprentices may be planned into this shift |
| `aktiv` | inactive shifts are not offered for planning |

Times are typed the way one speaks them: `8`, `830` and `8.30` become `08:00` and `08:30`
when the field is left. Anything unreadable is refused before saving, and a break must be
shorter than the shift.

**`Art` — the band.** `früh` and `spät` are the two halves of the day and the basis of the
rotation. `zwischen` marks the Zwischenschichten: an emergency means for days where neither
half fits, never a target of the derived demand. `Freier Tag` closes the times and the
break — a free day is not a shift but a day off: it counts 0 hours, takes no demand, ends a
run of working days and starts the rest rules again.

**Weekend.** Saturday and Sunday take no regular late shift. A late shift may be worked
there only when its name or its short name carries the marker `WE` (`S-WE`, `S-WE-AZ`).
Early shifts and Zwischenschichten are free.

**Apprentices.** A shift with `nur Azubis` accepts apprentices only; writing anybody else
into it is refused. The other way round stays open: an apprentice may work a regular shift
as well — which is why the planner can write the apprentice's days by hand before the
generator fills the rest.

How many people a day needs is **not** part of a shift — that is asked of the day, see
[Staffing demand](/audiocustoms/WHERE_system/wiki/are-my-people/Demand).

## Ruhezeit und Arbeitszeit

| Setting | Default | What it decides |
| --- | --- | --- |
| `Ruhezeit zwischen zwei Schichten` | 11 h | rest between the end of one duty and the start of the next |
| `Höchstarbeitszeit pro Tag` | 10 h | a single duty longer than this is refused |
| `Höchstarbeitszeit pro Woche` | 48 h | the sum of a calendar week |
| `Max. Arbeitstage in Folge` | 6 | the longest run without a day off |
| `Min. Arbeitstage in Folge` | 1 | the fewest days of a block before a day off — a wish of the generator, not a refusal |
| `Schichtwechsel nach` | 14 Tage | how long an employee stays in one band before the other one becomes a choice |
| `freie Tage pro Woche` | 1 | the days off a week has to keep |

**The rotation.** The first worked day of a band starts a block; for the set number of days
the other band is no choice for that employee. The board greys such a shift out and marks it
with `· bleibt (14 Tage)`; the generator leaves the row open instead of switching the person
and reports it as a gap. A free day does not end a block, a Zwischenschicht neither starts
nor ends one.

## Pausen

| Setting | Default |
| --- | --- |
| `Pause ab Arbeitszeit` | 6 h |
| `Dauer der Pause` | 30 min |
| `lange Pause ab Arbeitszeit` | 9 h |
| `Dauer der langen Pause` | 60 min |

## Planung

`Planungshorizont` is a number plus `Wochen` or `Monate` — how far ahead the generator
looks. With months the period starts on the 1st.

## Stundenkonto

`Über-/Minusstunden zählen ab` sets the day the balance of the `+/−` column starts. Without
a date it is 1 January. The balance runs from that day to the end of the shown month.

## Woche und Abwesenheiten

| Switch | Default | What it decides |
| --- | --- | --- |
| `Sonntagsarbeit erlaubt` | no | without it a Sunday shift is refused wherever it is written |
| `Kompensation` | no | a worked Sunday is compensated on another weekday |
| `24 + 11 Stunden Ruhezeit` | yes | after a worked Sunday a whole day stays free, and the duty after it may only start after the ordinary rest as well |
| `6-Tage-Woche: alle 6 Wochen ein ganzes Wochenende (Sa + So) frei` | yes | with six working days a week every sixth weekend stays free |
| `Auszubildende/r nie allein in einer Schicht` | yes | an apprentice always needs a colleague who is no apprentice, in the same shift |
| `Feiertagsarbeit erlaubt` | no | without it a shift on an imported public holiday is refused |
| `Urlaub und Abwesenheiten berücksichtigen` | yes | the plan respects vacation and sick days |

The two Sunday switches are stored as "off" while `Sonntagsarbeit erlaubt` is off.

**The apprentice rule** is not checked when a cell is written — the planner often sets the
apprentice's days first. It is what the **print check** asks before the plan leaves the
house, and the window then offers `Trotzdem drucken`. The generator keeps the rule by
itself: it plans apprentices only into apprentice shifts, and never alone.

## Urlaub und Krankheit

`1 Urlaubstag entspricht` and `1 Krankheitstag entspricht` are the hours an absence costs
and adds to the `Ist` time of the month (default 8,00 h each). `Farbe Urlaub` and
`Farbe Krank` colour those cells on the board and on the sheet.

## Feiertage und Ferien

See [Holidays and school holidays](/audiocustoms/WHERE_system/wiki/are-my-people/Holidays) — three import switches, a
`Bundesland`, `Prüfen und laden`, two display switches and two colours.

## Where the rules apply

- A **series** of days (`Tage in Folge`) stops at the first day that breaks a rule, and the
  board says which one: `6 von 7 Tagen eingetragen — So., 22.11.2026: höchstens 6 Tage in
  Folge.`
- The **generator** never writes a cell that breaks one and reports what stayed open.
- The **print check** reads the whole month — including the days before and after it — and
  lists every cell that breaks a rule.

A single cell placed by hand is the planner's decision: it is written, and the check before
printing is where it shows up.
