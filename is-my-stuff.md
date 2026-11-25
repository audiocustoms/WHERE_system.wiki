# WHERE - is my stuff?

The core product: what the house owns, where it stands, and who it belongs to.

`WHERE - is my stuff?` is the product every other one builds on. It brings the articles,
the addresses, the stock and the warehouses, and — because everything else refers to them —
the accounts, the rights and the tenants.

## The dashboard

The application opens on the dashboard (`/`). It is the start page of the installation:
the tiles of the sidebar, the areas of the product and, for the administration, the state
of the module registry.

## Articles

`Artikel` opens the article list. It is built like every list of the application: the
filters on the left (active and inactive, article groups, warehouses), the list with its
quick search in the middle, `Artikel +` on the right.

A click on a row opens the article mask. It carries the whole article: number, name,
supplier, group, purchase and sale data, the stock per warehouse, the rental and sale
prices, the technical data, six text blocks, dimensions, the inspection data and the
picture. The register tabs — suppliers, pyro — hold the addresses that belong to the
article.

The stock of an article is kept per warehouse and storage location. `Lager` shows the
stock level of every device and lets you post an incoming goods receipt; a warehouse and
its places are maintained in `Admin → Lager und Lagerplätze`.

Most fields are master data and are maintained in the admin area:
`Admin → Artikeleinstellungen` (groups, units, the fields the masks offer),
`Admin → Artikelgruppen`, `Admin → Lager und Lagerplätze`.

## Addresses

`Adressen` opens the address list; `Adresse +` creates a new one. The mask carries the
usual fields plus the function of the address in the house — customer, supplier, both —
and the tab for the contact persons.

Duplicate numbers and missing numbers are caught before saving: an address without a
number is taken from the number series of its kind, and a number that is already in use is
refused. The `Adresseinstellungen` in the admin area decide the number ranges and the
defaults of the mask.

Addresses are used everywhere else: as the customer of an order, as the supplier of an
article, as the venue of an appointment.

## Searching

The search windows of the header search articles and addresses by every field at once. A
search result opens the record; a double click opens it in its own window, so several
records can stay open side by side.

## Calendar

`Kalender` shows the appointments of the house: `Tag`, `Woche`, `Monat` and `Jahr`, with
the appointments of the period, their times and their venues. Appointments can be created,
moved and edited in the mask. A series of appointments repeats over a period.

## Import

`Import` takes rows from a CSV file into the articles or the addresses. Every row goes
through the same checks as the mask: an existing customer or supplier number is taken from
the number series, a missing article number is filled, and a rejected row is named with
its line instead of stopping the import.

## Administration

The admin area is the master data of the installation and asks for the administrative
right:

| Area | Content |
| --- | --- |
| `Adresseinstellungen`, `Artikeleinstellungen`, `Auftragseinstellungen` | number ranges, defaults and the fields of the masks |
| `Banken`, `Bankverbindungen` | the banks and the accounts of the house |
| `Mandanten` | the tenants: own company, sister houses, partners — each with its own database |
| `Benutzerverwaltung` | accounts, groups and rights, sign-in |
| `Nummernkreisläufe` | the number series of the house |
| `Lager und Lagerplätze` | warehouses and their places |
| `Modulverwaltung` | which products of the family are installed |

The detailed pages for the core product are still being written. Until they are here, the
repository's `README.md` describes every page of this product in the same way.
