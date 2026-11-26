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

`Articles` opens the article list. It is built like every list of the application: the
filters on the left (active and inactive, article groups, warehouses), the list with its
quick search in the middle, `Article +` on the right.

A click on a row opens the article mask. It carries the whole article: number, name,
supplier, group, purchase and sale data, the stock per warehouse, the rental and sale
prices, the technical data, six text blocks, dimensions, the inspection data and the
picture. The register tabs — suppliers, pyro — hold the addresses that belong to the
article.

The stock of an article is kept per warehouse and storage location. `Stock` shows the
stock level of every device and lets you post an incoming goods receipt; a warehouse and
its places are maintained in `Admin → Stock & storage locations`.

Most fields are master data and are maintained in the admin area: `Admin → Article`
for the groups, units and fields the masks offer, `Admin → Stock & storage locations`
for the warehouses and their places.

## Stock

The `Stock` menu carries four pages of its own, all of them readable with the article
read right:

**`Stock value`** (`/stock-value`) — what the stock is worth. One line per article and
warehouse with `Quantity` and `Value`, filtered by `All warehouses` or a single one; the
foot of the table adds up the value, and `Product group` groups the lines the way the
articles are grouped.

**`Procurement`** (`/procurement`) — what should be reordered. The page reads the
`Consumption` of a period (`30`, `90` or `365` days), compares it with the stock of a
warehouse and suggests what to order. A tick chooses the lines, `Order …` turns them into
purchase orders — one per supplier.

**`Purchase orders`** (`/purchase-orders`) — the orders themselves, filtered by `Status`
(`All`, `open`, `closed`, `cancelled`). An order takes a supplier, a number from the number
series and one line per article with quantity and price; lines can be added and removed.
`Close` books the goods as received, `Cancel the order` ends it without a booking.

**`Stocktake`** (`/stocktaking`) — counting. `Start stocktake` creates one for a
`<warehouse>` on a date and copies every line that stands in it; the state goes `running`,
`closed` or `cancelled`. Every line carries the quantity the system holds and a field for
the `Counts`, with `counted by` and a note. `Finish stocktake` books the `Difference` of
every line as a correction, `Cancel stocktake` ends it without booking.

## Addresses

`Addresses` opens the address list; `Address +` creates a new one. The mask carries the
usual fields plus the function of the address in the house — customer, supplier, both —
and the tab for the contact persons.

Duplicate numbers and missing numbers are caught before saving: an address without a
number is taken from the number series of its kind, and a number that is already in use is
refused. `Admin → Address` decides the number ranges and the defaults of the mask.

Addresses are used everywhere else: as the customer of an order, as the supplier of an
article, as the venue of an appointment.

## Searching

The search windows of the header search articles and addresses by every field at once. A
search result opens the record; a double click opens it in its own window, so several
records can stay open side by side.

## Calendar

`Calendar` shows the appointments of the house: `Day`, `Week`, `Month` and `Year`, with
the appointments of the period, their times and their venues. Appointments can be created,
moved and edited in the mask. A series of appointments repeats over a period.

## Import

`Import` takes rows from a CSV file into the articles or the addresses. Every row goes
through the same checks as the mask: an existing customer or supplier number is taken from
the number series, a missing article number is filled, and a rejected row is named with
its line instead of stopping the import.

## Administration

The admin area is the master data of the installation and asks for the administrative
right. The menu is grouped:

| Group | Entries |
| --- | --- |
| `System settings` | `Addresses`, `Articles`, `Stock & storage locations`, `Number series`, `Languages`, `Status`, `Currencies` |
| `Modules` | `Module management`, `Tenants`, `REST interface` |
| `Administration` | `User management`, `Backup`, `Licence`, `Login & logout` |

`Orders`, `Bank - SWIFT/BIC list` and `Bank accounts` appear in the same menu as soon as
`WHERE - does my stuff go?` or `WHERE - is my money?` is installed.

The address and article pages open a settings page of their own: `Address settings` and
`Article settings` — number ranges, the fields a mask offers and the defaults of a new
record.

The detailed pages for the core product are still being written. Until they are here, the
repository's `README.md` describes every page of this product in the same way.
