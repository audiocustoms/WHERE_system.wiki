# Disposition and flags

The disposition is what happens in the house, day by day: the performance at 19:30, the
rehearsal at 10:00, the technical set-up. It is the input of the plan — from it the module
derives how many people are needed and which shift serves which event.

## What a disposition consists of

Every row of the board that carries a location is a house. Below it stand the days of the
month, and in every day cell the events of that house:

```
19:30   Cosi fan tutte BO
21:00   i.A. an die Vorstellung
```

The time stands in a narrow column, the text next to it. Both stay editable. Each event may
carry a **flag** — the short code of its kind: `Vst` (performance), `Probe`, `TE`
(technical set-up), `BO` (stage orchestra rehearsal), `GP` (dress rehearsal).

## Importing a disposition from PeM

`Import / Export` on the board has an `Import` block. Its scope `Disposition (PeM)` takes the
xlsx export of the scheduling system:

1. Choose `Month` and `Year` at the top of the window — the file carries no year.
2. Choose the file.
3. `Check file` reads it without writing. The window then shows how many rows, days and
   locations the file carries, which locations are named and the warnings.
4. `Import` writes it.

Two switches decide what happens:

- `Replace entries of this month` (on by default) empties the month before writing.
  Unticked, the events are appended to what is there.
- `Also take rows without a time` keeps cells like `i.A. an die Vorstellung`
  that carry no time. Off, they are dropped.

**A disposition is imported once per month.** Importing the same planning a second time
into a month that still carries its events is refused; the window says
`This file was already written for November 2026 — repeat only with “Replace entries of
this month”.` and keeps `Import` disabled until the switch is ticked. The same file is
recognized even when PeM wrote a fresh file around it — the content is compared, not the
bytes.

**The flags come along.** A code the file uses that the master data does not have is
created during the import, with the crew the legend of the theatre knows for it. A location
that already exists (ignoring upper and lower case) is reused; a new one is created.

**Locations the import creates get their crew once.** A house that was configured before
keeps exactly what it has — its own numbers are never overwritten by an import.

How the file is read: PeM writes a print layout, so the rows are found by the merged cells
of the location block and the days by the date header (`01.12`). The flag of an event is a
code at the end of its first line (`Max und Moritz Vst`, `Cosi fan tutte BO 1`); a number
behind it is skipped, notes in the lines below are no flag. Only the day cells up to the
staff plan are read.

## Editing a day by hand

A click on a day cell of a row opens the day: one line per event with its time, its text
and a flag selector (`Vst · Vorstellung`, `Probe · Probe`, … or `— no flag —`).

- `+ Add event` appends a line, `−` removes one.
- The time accepts `8`, `830`, `8.30` or `18:00` and is stored as `HH:MM`.
- `Save` writes the whole day, `Close` (and `Esc`) leave it as it was.

A day holds at most 50 events; a text has 1 to 200 characters.

## The flags

Flags live in the **`Settings` of a location** — a click on the name of a location row
of the board opens them.

`Presets` creates the flags of the theatre's legend with their numbers for every location.
The names are the ones the presets bring — they are data and stay German, the English
meaning stands beside them:

| Code | Name created | Meaning |
| --- | --- | --- |
| `Vst` | Vorstellung | performance |
| `Probe` | Probe | rehearsal |
| `TE` | Technische Einrichtung | technical set-up |
| `BO` | Bühnenorchesterprobe | stage orchestra rehearsal |
| `BEL` | Beleuchtungsprobe | lighting rehearsal |
| `Belkorr.` | Beleuchtungskorrekturen | lighting corrections |
| `HP1`, `HP2` | Hauptprobe 1 / 2 | dress rehearsal 1 / 2 |
| `GP` | Generalprobe | final dress rehearsal |
| `Premiere` | Premierenvorstellung | first night |
| `Dern` | Dernière | last performance |

`New` and `Delete` maintain a code (`Short name`, 1–20 characters, unique regardless of case)
and the name behind it (`Label`). `Create` adds it.

**The crew belongs to the house.** Every flag carries one row per position with the number
of people it needs **in this location** — a `Vst` in the Großes Haus asks for another crew
than a `Vst` in the Podium. `Position` and `Demand` are the two fields of a row;
`not relevant` counts everybody of the shift that no named position claims. A change saves
as soon as it is made.

A house without a single row for a flag shows up in the demand of its day as
`flag without staffing` — an empty house is named instead of staying silent.

`Foreman needed` above the flags switches the foreman of that house off: neither the
derived demand nor the generator plans a `Meister` there, and a hand-entered demand row for
it is dropped instead of becoming a gap.

## Where the disposition is used

- **The demand of a day** is derived from it — see [Staffing demand](/audiocustoms/WHERE_system/wiki/Demand).
- **The generator** takes the shift that serves an event from it, including the band and the
  rotation.
- **The board** shows the events in the rows, and the printed sheet prints them above the
  staff — see [Printing and export](/audiocustoms/WHERE_system/wiki/Print-and-export).

A day whose events no shift can serve is reported instead of being pushed into a shift: the
demand of that day names it, and the generator lists the day as unreadable.
