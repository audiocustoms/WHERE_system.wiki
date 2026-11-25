# Holidays and school holidays

The public holidays and the school holidays of the federal state are not typed in — they
are imported from a public source and then used by the board and by the rules.

## Importing

In `Master data → Staff → Duty plan`, the block `Public and school holidays`:

| Switch | What it imports |
| --- | --- |
| `Import public holidays` | the nationwide holidays of Germany |
| `Import regional holidays by federal state` | the holidays of the chosen `Federal state` |
| `Import school holidays by federal state` | the school holidays of the chosen `Federal state` |

Below the switches stand `Federal state`, `Year` and the button `Check and load`. The last
two switches need a federal state; without one the page says so instead of importing.

`Check and load` saves the settings and calls the source for the chosen year. The result
line names the year, the state and what was taken over — for example
`2026: 9 public holidays, 3 regional holidays, 4 school holiday periods loaded (Bayern).`
If one of the sources does not answer, the other lists are still stored and the missing one
is named; only when nothing could be loaded does the page report a failure.

The source is [OpenHolidays](https://openholidaysapi.org) — free, without a key, with the
names in German (`1. Weihnachtsfeiertag`, `Osterferien`). An import replaces the rows of
that year; a list whose source failed keeps what it had. Switching an import off stops
future ones — what is already stored stays.

## What the board shows

| Switch | Default | Effect |
| --- | --- | --- |
| `Show public holidays` | on | the day column of a holiday is tinted and the name stands under the date |
| `Show school holidays` | on | a school holiday gets a bar under the date row and its name at the start of the stretch |
| `Public holiday colour` | `#B45309` | the tint of the holiday column |
| `School holiday colour` | `#2563EB` | the bar of the school holidays |

Both display switches change **only the board**. The planning rules always read the
calendar: a hidden holiday still blocks a shift while `Work on public holidays allowed` is off. The
switches are disabled as long as nothing is imported for the shown period.

## What the rules do with it

With `Work on public holidays allowed` off:

- a series stops at a holiday and says so beneath the dates (`Work on public holidays is
  not allowed.`),
- a single cell on a holiday is refused,
- the generator never plans on that day and counts it among the open places.

School holidays and vacations are calendar information, not a block: the theatre plays in
the summer, so nothing is refused there.

## When a year changes

Import the next year once in December or January — the settings stay, only `Year` changes.
Nothing has to be cleaned up: an import replaces the rows of its own year.
