# Employees

The personnel file: who works in the house, in which department, with which contract.

## The list

`Personal` (`/people`) is built like every list of the application.

- **Left:** the filters — active and inactive, and the departments.
- **Middle:** the list with its quick search. It shows the personnel number, the name
  (last name and the first name as an initial), department, sub-department, position and
  the remaining vacation days.
- **Right:** `Mitarbeiter +` creates a new employee.

The list opens sorted by personnel number, ascending. A click on a column header sorts
ascending or descending; empty values come last, numbers are compared as numbers. A click
on a row opens the mask. The quick search looks through first and last name, personnel
number, department, sub-department and position at the same time.

An employee whose account is linked to the personnel file carries a green `✓` behind the
name — see *Employee and account* below.

## The mask

The mask has three tabs.

**Person** — name, title, birth date and place, nationality, marital status, address,
e-mail, telephone and mobile.

**Beschäftigung** — entry and exit, employment type, weekly hours, the working days per
week (1–7), the vacation days of the year (0–366, shown in the list as `Resturlaub`),
department, sub-department, position, location, cost centre, the supervisor and a note.

`Abteilung`, `Unterabteilung`, `Position` and `Standort` are selections over the master
data, in the order maintained there, with `—` for "none"
([master data](/audiocustoms/WHERE_system/wiki/are-my-people/Master-data)). A value that no longer stands in the master
data stays selectable, so opening and saving the mask never drops it.

Above the `Status` switch sits `Mitarbeiterart` / `Auszubildende/r` — it decides whether
the apprentice rule of the duty plan applies to this person. Below `aktiv` sits
`Disposition` with `nicht automatisch disponierbar`: ticked, the generator leaves this
person out. Planning them by hand on the board is unaffected.

**Qualifikationen** — a free list of qualifications per employee, deduplicated regardless
of upper and lower case.

The mask checks itself before saving: first and last name are mandatory, the e-mail needs
an `@`, the exit date may not lie before the entry date, weekly hours may not be negative,
the working days lie between 1 and 7, the vacation days between 0 and 366, and the birth
date may not lie in the future. A personnel number that is already in use is refused.

Deleting happens in the footer of the mask. An employee who is deleted takes their plan
entries of the past with them.

## Personal data

Birth date, place of birth, address as well as the social security and tax numbers belong
to the right for personal data (`personal.persoenliche-daten-sehen`). Without it the
application neither shows nor stores them, and the fields of the mask are locked. Hand the
right out deliberately — it is the only place where this data is visible.

## The personnel number

The number comes from the number series of the installation, is suggested by the mask from
`1001` upwards and also appears under `Admin → Nummernkreisläufe`. You may type your own
number; the series continues after the highest one used (a `P-1001` counts as 1001), so
the same number is not offered twice. If the field stays empty, the application assigns the
next number when it saves.

## Employee and account

An employee can be the person behind an account of the user administration. In
`Admin → Benutzerverwaltung` the row `Mitarbeiterliste` appears below `Anmeldename` as soon
as the personnel product is installed. Picking an employee fills the mask: the login name
as *first letter of the first name, dot, last name* (`m.apolloni`), the full name, the user
short name from the initials, the function from the position, telephone, mobile and e-mail.
One account belongs to one employee; a second employee that names the same account takes it
over from the first. Deleting the account takes the link away too — the personnel file
itself stays.

An account that is not linked to anybody shows `Benutzer nicht mit Personal verlinkt`.

## Handing the file on

`Import / Export` on the employee list writes the whole personnel file as a sheet and reads
it back, with a preview and without deleting anything. The columns and the rules are
described in [Exchanging master data](/audiocustoms/WHERE_system/wiki/are-my-people/Master-data-exchange).
