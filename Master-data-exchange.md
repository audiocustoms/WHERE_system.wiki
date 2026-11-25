# Exchanging master data

The three master-data pages of the module carry the same `Import / Export` and write sheets
that can be read back unchanged. That is how an installation is set up from the data of
another one — or how a large list is written once in a spreadsheet instead of in the mask.

## The three pages

| Page | Area | Columns |
| --- | --- | --- |
| `Master data → Staff → Departments and positions` | lists | `Liste; Name; Abteilung; Vorarbeiter` |
| `Master data → Staff` (the employee list) | employees | `Personalnummer; Anrede; Titel; Vorname; Nachname; Geburtsdatum; Geburtsort; Nationalität; Familienstand; Straße; PLZ; Ort; Land; E-Mail; Telefon; Mobil; Eintritt; Austritt; Beschäftigung; Wochenstunden; Arbeitstage; Urlaubstage; Position; Abteilung; Unterabteilung; Standort; Kostenstelle; Vorgesetzter; Sozialversicherungsnummer; Steuer-ID; Notiz; Aktiv; Azubi; Automatisch disponierbar; Qualifikationen` |
| `Master data → Staff → Duty plan` | shifts | `Kürzel; Name; Beginn; Ende; Pause; Band; Nur Azubis; Farbe; Aktiv; Ausgeschlossene Positionen` |

The column headers stay German in the English interface as well — a sheet is a format
between installations, and a file written before the language switch still has to be read.

In the lists sheet `Liste` is `Abteilungen`, `Unterabteilungen`, `Positionen` or
`Standorte`; `Abteilung` names the department of a sub-department and the sub-department a
location belongs to; `Vorarbeiter` (`ja`/`nein`) means something for a location only.

## The rules of the import

- **Only a few columns are required**: `Liste` and `Name` for the lists, `Vorname` and
  `Nachname` for the employees, `Name`, `Beginn` and `Ende` for the shifts. Every other
  column may be missing, and an empty cell keeps the field empty.
- **Dates** as `YYYY-MM-DD` or `DD.MM.YYYY`, **hours** with a comma or a full stop (or a
  decimal point), and the **qualifications** separated by `,` or `;`.
- **The key finds the record again**: the name of a list entry inside its list, the
  personnel number of an employee — or last and first name when there is none — and the
  short name of a shift, or its name when it has no short name.
- `Overwrite existing entries` is **off** by default. Without it the import only
  creates what the file brings and leaves every record it finds alone. With it, a record the
  file names again is overwritten.
- **Nothing is ever deleted.** A record that is missing from the file stays.
- `Show a preview before writing` is on: `Check file` shows how many rows would
  be created, changed and left unchanged, and every row it skips with its line. These
  warnings come from the server and stay German.

Press `Import` to write what the preview shows.

## What the sheets are good for

- **Setting up a new installation** from the master data of an existing one — write the
  sheets there, read them here.
- **Maintaining long lists in a spreadsheet**: forty positions with their colours are typed
  once in Excel, not forty times in a mask.
- **A backup of the master data** before a big change: the sheets are plain files and can be
  read back at any time.

Order matters the way the masks need it: departments before sub-departments before
locations, and the employee sheet after them if it names departments.

## Rights

Reading a file needs the read right of the personnel area, writing the edit right. The lists
and the shifts are maintained by the administration in their masks, so their files also ask
for the administrative right. The employee sheet carries birth dates, addresses and social
security numbers — it needs the right for personal data.
