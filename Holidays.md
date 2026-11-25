# Holidays and school holidays

The public holidays and the school holidays of the federal state are not typed in — they
are imported from a public source and then used by the board and by the rules.

## Importing

In `Stammdaten → Personal → Dienstplan`, the block `Feiertage und Ferien`:

| Switch | What it imports |
| --- | --- |
| `Importiere gesetzliche Feiertage` | the nationwide holidays of Germany |
| `Importiere regionale Feiertage nach Bundesland` | the holidays of the chosen `Bundesland` |
| `Importiere Ferien nach Bundesland` | the school holidays of the chosen `Bundesland` |

Below the switches stand `Bundesland`, `Jahr` and the button `Prüfen und laden`. The last
two switches need a `Bundesland`; without one the page says so instead of importing.

`Prüfen und laden` saves the settings and calls the source for the chosen year. The result
line names the year, the state and what was taken over — for example
`2026: 9 gesetzliche Feiertage, 3 regionale, 4 Ferienzeiträume geladen (Bayern).`
If one of the sources does not answer, the other lists are still stored and the missing one
is named; only when nothing could be loaded does the page report a failure.

The source is [OpenHolidays](https://openholidaysapi.org) — free, without a key, with the
names in German (`1. Weihnachtsfeiertag`, `Osterferien`). An import replaces the rows of
that year; a list whose source failed keeps what it had. Switching an import off stops
future ones — what is already stored stays.

## What the board shows

| Switch | Default | Effect |
| --- | --- | --- |
| `Feiertage anzeigen` | on | the day column of a holiday is tinted and the name stands under the date |
| `Ferien anzeigen` | on | a school holiday gets a bar under the date row and its name at the start of the stretch |
| `Farbe Feiertag` | `#B45309` | the tint of the holiday column |
| `Farbe Ferien` | `#2563EB` | the bar of the school holidays |

Both display switches change **only the board**. The planning rules always read the
calendar: a hidden holiday still blocks a shift while `Feiertagsarbeit erlaubt` is off. The
switches are disabled as long as nothing is imported for the shown period.

## What the rules do with it

With `Feiertagsarbeit erlaubt` off:

- a series stops at a holiday and says so (`blocked.reason = holiday`, on the board as a
  German sentence),
- a single cell on a holiday is refused,
- the generator never plans on that day and reports the day as a gap with the reason
  `holiday`.

School holidays and vacations are calendar information, not a block: the theatre plays in
the summer, so nothing is refused there.

## When a year changes

Import the next year once in December or January — the settings stay, only `Jahr` changes.
Nothing has to be cleaned up: an import replaces the rows of its own year.
