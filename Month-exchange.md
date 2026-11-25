# Exchanging a month

`Import / Export` on the board is one window for both directions: a month goes out, and a
month comes back in. It is how a plan written on one machine reaches the next one — and how
the disposition of the planning software comes in.

## The window

`Month` and `Year` at the top decide which month both blocks work on — not the month the
board happens to show.

Three switches, all of them meaningful for the import:

| Switch | Default | Meaning |
| --- | --- | --- |
| `Show a preview before writing` | on | `Check file` reads the file and shows what it carries before anything is written; off, the same click writes |
| `Replace entries of this month` | on | the month is emptied first — a sheet is a whole month. Off, the rows are added to what is there |
| `Also take rows without a time` | on | keeps disposition cells like `i.A. an die Vorstellung` that carry no time |

The preview names how many rows, days and locations (or people) the file carries, how many
entries the month already holds, and every row that will be skipped.

Warnings about the content of a file (`Zeile 12: „31.02.2026“ ist kein Datum.`) are
written by the server and stay German, also in the English interface — the interface is
translated, the messages of the import are not.

Appending a sheet that already stands in the month is refused — a second click cannot double
a month.

## The two sheets of the module

`Disposition only, incl. locations` and `Duties only` write the module's own exchange files, and the
same scopes read them back.

| Sheet | Columns |
| --- | --- |
| `Disposition only, incl. locations` | `Standort; Datum; Beginn; Titel; Kennzeichen; Ignoriert` |
| `Duties only` | `Personalnummer; Name; Datum; Art; Schicht; Beginn; Ende; Pause; Notiz` |

The column headers and the values of `Art` stay German in the English interface as well —
the sheets are a format between installations, and a file written before the language switch
still has to be read. `Art` is `Schicht`, `Zeitfenster`, `Krank` or `Urlaub`; `Kennzeichen`
is the flag code, `Ignoriert` is `ja` or empty.

- The disposition carries **one row per event**, ordered by the locations of the master
  data, then by day and by time. `Ignoriert` is `ja` for an event the planner set aside.
- The plan carries **one row per cell**. `Schicht` holds the short name of the shift (also
  `FT` and `SoFT` for a free day); `Beginn`, `Ende` and `Pause` belong to a `Zeitfenster`;
  `Notiz` is the note of the cell. The sheet lists everybody the plan may hold a cell for —
  inactive people included, because an import with `Replace entries of this month` clears
  the month and a missing person would lose their days.

Both are `;`-separated CSV (UTF-8 with BOM) or XLSX with one sheet. Dates are read as
`TT.MM.JJJJ` or `JJJJ-MM-TT`.

## A file of another month

The day of the month is kept: the disposition of December becomes the disposition of
January, and the window names that move once. That notice, like every warning and every
refusal of an import, comes from the server and stays German:
`Die Tage der Datei lagen im Dezember 2026; geschrieben wurde der Januar 2027 (286 Zeilen).`

What does not fit is skipped and named with its line: a day the chosen month does not have
(the 31st of February), an unknown personnel number, an unknown shift, a time window without
start or end.

## Scope `Disposition (PeM)`

The third scope takes the xlsx export of the scheduling software. It is described in
[Disposition and flags](/audiocustoms/WHERE_system/wiki/Disposition).

## After the import

The board reloads the month. `Actual` hours, the demand badge and the counters of the footer
follow the imported cells at once.
