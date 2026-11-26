# WHERE

**Warehouse logistics and operations software for theatre companies.**

WHERE is one application family for the whole house: what you own, where it stands, who
works when, and what it costs. Every product works on the same database and the same
tenants, so a second product you install later continues where the first one started.

This wiki is the manual for using the application. The technical documentation — how to
build it, the configuration, the schema — lives in the
[repository](https://github.com/audiocustoms/WHERE_system): `README.md` and `BUILD.md`.

## The products

| Product | What it is for | Manual |
| --- | --- | --- |
| **WHERE - is my stuff?** | Articles, addresses, stock, warehouses — the core | [is-my-stuff](/audiocustoms/WHERE_system/wiki/is-my-stuff) |
| **WHERE - are my people?** | Employees, shifts, the duty plan | [are-my-people](/audiocustoms/WHERE_system/wiki/are-my-people) |
| **WHERE - does my stuff go?** | Orders, package slips, rental and sale prices | [does-my-stuff-go](/audiocustoms/WHERE_system/wiki/does-my-stuff-go) |
| **WHERE - is my money?** | Accounting, banks, invoices | [is-my-money](/audiocustoms/WHERE_system/wiki/is-my-money) |

You do not need all four. Each one runs on its own — as a single workstation with its own
database, or as a workstation on a central server — and each one joins the others as soon
as they are installed on the same installation.

## What stays the same everywhere

**One database.** The first product that starts creates the database. Every later product
finds it, joins it, and works in the same tenants as the first. Nothing is copied between
the products, nothing has to be entered twice.

**One sign-in.** Accounts, rights and tenants are managed once, in
`Admin → User management`, and hold for every product of the installation.

**One window.** Every product opens the same kind of window: a sidebar with the areas, a
working area in the middle, a header with the tenant and the signed-in account. Every
window closes with `Esc`, exactly as its `Cancel` does — including the question that
button asks when input would be lost. Closing the application (`File → Quit`, `Ctrl+Q`)
asks once as well: `Really quit the application?`

**One language.** The interface speaks German or English — `File → Personal settings`,
`Interface language`, `Automatic (system language)` by default. This manual quotes the
English labels. Rights, flag codes, department and location names and the column headers of
the exchange sheets keep their German names: they are data of the installation, not labels
of the interface.

**Empty installation.** The manual is written as for a database with no data of its own.
Wherever an example needs a record, it stands in angle brackets: `<department>`,
`<sub-department>`, `<position>`, `<location>`, `<shift>`, `<flag>`, `<employee>`.
Nothing here assumes names, codes or numbers of a particular house.

**The same paths.** `Admin → …` is master data and settings and asks for the
administrative right. A product's working pages live under their own path and check their
own right.

## Where to start

1. **Sign in.** A fresh installation brings one account: `admin` with the password
   `123456789`. The application asks for a new password on the first sign-in.
2. **Open the product.** The tiles of the sidebar lead to the working pages; the product
   you are in decides which ones are shown.
3. **Set up master data.** Departments, positions and locations under
   `Master data → Staff → Departments and positions`; articles and addresses in the core.
4. **Work.** Everything else is done on the working pages — the article list, the address
   list, the duty plan.

## Installing a further product

`Admin → Module management` shows every product that is compiled into the installation and
whether it is installed. Installing one takes effect at once: its menus, pages and fields
appear, and it uses the database and the tenants that are already there. Removing it hides
them again — the data stays.
