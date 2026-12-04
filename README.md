database
========

## Schema

Available in [tables.sql](tables.sql) file.

The [PocketBase schema](pocketbase/) shares the MMEX v21 table and field
baseline. It includes the collection import and default data used by the
WebApp; PocketBase IDs, rules, indexes and storage semantics are distinct
from SQLite. See [PocketBase maintenance](pocketbase/README.md).

## Schema Diagram

A Mermaid ER diagram is available in [uml.md](uml.md). Below is a text-based overview of the core tables and their relationships.

### Core Entity Relationships

```
┌──────────────────┐       ┌─────────────────────┐       ┌──────────────────┐
│  ACCOUNTLIST_V1  │──1:N  │ CHECKINGACCOUNT_V1  │──1:N  │ SPLITTRANSACTIONS│
│                  │       │                     │       │       V1         │
│ ACCOUNTID (PK)   │       │ TRANSID (PK)        │       │                  │
│ ACCOUNTNAME      │       │ ACCOUNTID (FK)      │       │ SPLITTRANSID(PK) │
│ ACCOUNTTYPE      │       │ TOACCOUNTID         │       │ TRANSID (FK)     │
│ CURRENCYID (FK)  │       │ PAYEEID (FK)        │       │ CATEGID (FK)   │
└────────┬─────────┘       │ TRANSCODE           │       │ SPLITAMOUNT      │
         │                 │ TRANSAMOUNT         │       │ NOTES            │
         │                 │ CATEGID (FK)        │       └──────────────────┘
         │                 │ TRANSDATE           │
         ▼                 └──────────┬──────────┘
┌──────────────────┐                  │
│ PAYEE_V1         │          ┌───────┴────────┐
│ PAYEEID (PK)     │          │BILLSDEPOSITS_V1│
│ PAYEENAME        │          │                │
│ CATEGID (FK)     │          │ BDID (PK)      │
└────────┬─────────┘          │ ACCOUNTID(FK)  │
         │                    │ PAYEEID (FK)   │
         │ 1:N                │ TRANSCODE      │
         ▼                    │ TRANSAMOUNT    │
┌──────────────────┐          │ CATEGID (FK)   │
│ CATEGORY_V1      │          │ TRANSDATE      │
│                  │◄─────────┘                │
│ CATEGID (PK)     │  N:1                      └──────────────────┘
│ CATEGNAME        │
│ PARENTID (FK)    │  Budget
└────────┬─────────┘
         │ 1:N
         ▼
┌──────────────────┐
│ BUDGETTABLE_V1   │
│                  │
│ BUDGETENTRYID(PK)│
│ BUDGETYEARID(FK) │
│ CATEGID (FK)     │
│ PERIOD           │
│ AMOUNT           │
└──────────────────┘
```

### All Tables Overview

| Table | Description |
|-------|-------------|
| `ACCOUNTLIST_V1` | Bank accounts, cash, credit cards, assets, loans |
| `CHECKINGACCOUNT_V1` | Main transaction table (withdrawals, deposits, transfers) |
| `SPLITTRANSACTIONS_V1` | Split amounts for split transactions |
| `BILLSDEPOSITS_V1` | Recurring bills and deposits |
| `PAYEE_V1` | Payees (people/companies you transact with) |
| `CATEGORY_V1` | Hierarchical income/expense categories |
| `BUDGETTABLE_V1` | Budget entries by year and category |
| `BUDGETSPLITTRANSACTIONS_V1` | Split amounts for recurring bill transactions |
| `BUDGETYEAR_V1` | Budget years |
| `CURRENCYFORMATS_V1` | Supported currencies and formatting |
| `CURRENCYHISTORY_V1` | Currency exchange rate history |
| `ASSETS_V1` | Fixed assets (property, car, etc.) |
| `STOCK_V1` | Stocks held in investment accounts |
| `STOCKHISTORY_V1` | Stock price history |
| `SHAREINFO_V1` | Stock share details per transaction |
| `TRANSLINK_V1` | Links transactions to stocks/assets |
| `TAG_V1` / `TAGLINK_V1` | Tagging system for flexible categorization |
| `ATTACHMENT_V1` | File attachments to transactions/records |
| `CUSTOMFIELD_V1` / `CUSTOMFIELDDATA_V1` | Custom user-defined fields |
| `SETTING_V1` | Application settings |
| `REPORT_V1` | Saved reports (SQL/Lua content) |
| `INFOTABLE_V1` | System info (e.g., data version) |
| `USAGE_V1` | Usage analytics JSON |

### Relations Not Implemented at SQL Level

Some relationships are determined by text type fields rather than foreign keys:

* `CUSTOMFIELDDATA.REFID` — depends on `CUSTOMFIELD.REFTYPE`
* `ATTACHMENT.REFID` — depends on `ATTACHMENT.REFTYPE`
* `TRANSLINK.LINKRECORDID` — depends on `TRANSLINK.LINKTYPE`
* `TAGLINK.REFID` — depends on `TAGLINK.REFTYPE`

For the full Mermaid ER diagram, see [uml.md](uml.md). For an interactive diagram, visit [dbdiagram.io](https://dbdiagram.io/d/640ba8f4296d97641d871522).

## Initialization

Initial category / subcategory hierarchy:

* Bills
  * Telephone
  * Electricity
  * Gas
  * Internet
  * Rent
  * Cable TV
  * Water
* Food
  * Groceries
  * Dining out
* Leisure
  * Movies
  * Video Rental
  * Magazines
* Automobile
  * Maintenance
  * Gas
  * Parking
  * Registration
* Education
  * Books
  * Tuition
  * Others
* Homeneeds
  * Clothing
  * Furnishing
  * Others
* Healthcare
  * Health
  * Dental
  * Eyecare
  * Physician
  * Prescriptions
* Insurance
  * Life
  * Home
  * Health
  * Auto
* Vacation
  * Travel
  * Lodging
  * Sightseeing
* Taxes
  * Income Tax
  * House Tax
  * Water Tax
  * Others
* Miscellaneous
* Gifts
* Income
  * Salary
  * Reimbursement/Refunds
  * Investment Income
* Other Income
* Other Expenses
* Transfer
