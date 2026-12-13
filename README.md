# Dynamics 365 F&O - Car Rental Module and System Extensions

A Dynamics 365 Finance & Operations solution on the USR layer, with every custom object prefixed `CR_`. The solution holds four models:

| Model | What it holds |
| --- | --- |
| `Rent` | The car rental module: tables, form, number sequences and rental logic |
| `CR_LookUp` | Lookup and number sequence work on standard F&O objects |
| `CR_DriverInfo` | Driver data, plus extensions on sales and production forms |
| `Reports` | A Data Provider report and a `CustTable` extension |

The car rental module began as the project of the 80-hour Microsoft Dynamics 365 Developer Course at Pioneers Gen Academy, which covered Dynamics 365 Finance and Operations Basic Development and Extension Core. The extension and reporting work in the other three models goes beyond that coursework.

## Car rental module

A rental agreement has a header and lines, the same shape as a sales order. The header carries the customer, contract date, total amount and a posted flag; each line carries one car for a date range with a daily rate, number of days and a line amount.

| Table | What it holds |
| --- | --- |
| `CR_CarTable` | Car master. Status covers available, under maintenance and out of service. |
| `CR_RentTable` | Rental header: rent ID, customer, credit limit, contract date, total amount, posted flag. |
| `CR_RentLine` | Rental lines: rent ID, car, from and to dates, daily rate, number of days, line amount, line number. |
| `CR_CarStaging` | Staging table for car records. |
| `CR_CustTmp` | Temp table used by the report. |

`CR_RentNumberSeq` and `CR_CodeNumSeq` supply rental IDs and codes. The form `CR_CarTransaction` shows the header and its lines together, with a Post action that locks a rental against further edits and deletes once it is posted.

## Business rules

- **Overlap validation.** A car cannot be rented for a period that overlaps an existing line for the same car. The save is blocked.
- **Availability.** Availability is derived from overlapping rental periods rather than a stored flag, so a car becomes bookable again as soon as its rental period ends. The status field covers states that are not time based: available, under maintenance and out of service.
- **Line numbering.** Each line takes the highest line number for its rental plus one, calculated before the line is saved so the number is stored with the record.
- **Header total.** The header total is summed from the lines after every change, and the header is refreshed on the form, so the total is current as soon as a line is added, edited or deleted.
- **Posted lock.** Editing and deleting are blocked on a posted rental.

## Extensions on standard objects

**Form extensions**

- `CustTable`
- `SalesTable`, `SalesEditLines`, `CustInvoiceJournal`, `ProdTableListPage`
- `InventItemGroup`, `InventJournalMovement`

**Table extensions**

- `CustTable`, `SalesLine`, `PurchLine`
- `InventItemGroup`, `InventJournalTable`

**Classes**

- `CR_CodeNumseq`, `CR_RentNumberSeq` - number sequences
- `CR_LookUp`, `CR_saleslookup`, `CR_NumseqEvent` - lookup logic and number sequence events
- `CR_DriverInfo`, `CustTable_CarRentalModel`, `SalesLine_CarRentalModel`, `PurchLine_CarRentalModel`

**Base enums**

- `CarStatus` - available, under maintenance, out of service
- `RentStatus` - state of the rental agreement

## Reporting

`CR_CustReport` is a Data Provider report built from:

- `CR_CustDP` - the data provider class
- `CR_CustTransactionContract` and `CR_AccountTransactionContract` - the contract classes
- `CR_custQuery` - the query
- `CR_CustTmp` - the temp table that holds the report data
- `CR_CustReportDP` - the output menu item

The `SalesInvoiceCR` dataset was extended with `CR_CarNumber` and `CR_DriverName`, and `CR_DriverInfo` supplies the driver data used on the document.

## Security

Privileges and roles cover the custom tables, forms and reports, so access to the rental objects is granted through the model's own security objects rather than administrator rights.

## Screenshots

![Car transaction form](docs/screenshots/car-transaction-form.png)
![Rental lines and amount calculation](docs/screenshots/rental-lines.png)
![Customer transaction report](docs/screenshots/cust-report.png)

## How to run

Requires a Dynamics 365 Finance & Operations development environment (Visual Studio with the F&O development tools).

1. Open the `CarRentalModel` solution and build the four models.
2. Synchronise the database for the custom tables, then set up the number sequences `CR_RentNumberSeq` and `CR_CodeNumSeq`.
3. Open the `CR_CarTransaction` form to create a rental, and run the report with `?mi=Output:CR_CustReportDP` on the environment URL.
