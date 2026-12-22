---
layout: default
title: Database
permalink: /
---

# Database

## Schema

Available in [tables.sql](tables.sql) file.

The [PocketBase schema](pocketbase/) shares the MMEX v21 table and field
baseline. It includes the collection import and default data used by the
WebApp; PocketBase IDs, rules, indexes and storage semantics are distinct
from SQLite. See [PocketBase maintenance](pocketbase/README.md).

## Schema Diagram

The full Mermaid ER diagram with all table attributes follows below.

```mermaid
erDiagram
    ACCOUNTLIST_V1 ||--o{ CHECKINGACCOUNT_V1 : "ACCOUNTID"
    ACCOUNTLIST_V1 ||--o{ BILLSDEPOSITS_V1 : "ACCOUNTID|TOACCOUNTID"
    ACCOUNTLIST_V1 ||..o{ ASSETS_V1 : "ASSETNAME=ACCOUNTNAME (name match)"
    ACCOUNTLIST_V1 ||--o{ STOCK_V1 : "HELDAT"
    CURRENCYFORMATS_V1 ||--o{ ACCOUNTLIST_V1 : "CURRENCYID"
    CURRENCYFORMATS_V1 ||--o{ CURRENCYHISTORY_V1 : "CURRENCYID"
    CURRENCYFORMATS_V1 ||--o{ ASSETS_V1 : "CURRENCYID"
    CATEGORY_V1 ||--o{ BUDGETTABLE_V1 : "CATEGID"
    CATEGORY_V1 }|--o{ CATEGORY_V1 : "PARENTID"
    CATEGORY_V1 ||--o{ CHECKINGACCOUNT_V1 : "CATEGID"
    CATEGORY_V1 ||--o{ SPLITTRANSACTIONS_V1 : "CATEGID"
    CATEGORY_V1 ||--o{ BUDGETSPLITTRANSACTIONS_V1 : "CATEGID"
    CATEGORY_V1 ||--o{ PAYEE_V1 : "CATEGID"
    PAYEE_V1 ||--o{ CHECKINGACCOUNT_V1 : "PAYEEID"
    PAYEE_V1 ||--o{ BILLSDEPOSITS_V1 : "PAYEEID"
    BUDGETYEAR_V1 ||--o{ BUDGETTABLE_V1 : "BUDGETYEARID"
    CHECKINGACCOUNT_V1 ||--o{ SPLITTRANSACTIONS_V1 : "TRANSID"
    CHECKINGACCOUNT_V1 ||--o{ TRANSLINK_V1 : "CHECKINGACCOUNTID"
    TRANSLINK_V1 }|--|| STOCK_V1 : "LINKRECORDID (linktype=stock)"
    TRANSLINK_V1 }|--|| ASSETS_V1 : "LINKRECORDID (linktype=asset)"
    CHECKINGACCOUNT_V1 ||--o{ SHAREINFO_V1 : "CHECKINGACCOUNTID"
    BILLSDEPOSITS_V1 ||--o{ BUDGETSPLITTRANSACTIONS_V1 : "TRANSID"
    STOCK_V1 ||--o{ STOCKHISTORY_V1 : "SYMBOL"
    ATTACHMENT_V1 }|--|| CHECKINGACCOUNT_V1 : "REFID (linktype=transaction)"
    ATTACHMENT_V1 }|--|| BILLSDEPOSITS_V1 : "REFID (linktype=scheduled)"
    ATTACHMENT_V1 }|--|| STOCK_V1 : "REFID (linktype=stock)"
    ATTACHMENT_V1 }|--|| ASSETS_V1 : "REFID (linktype=asset)"
    CUSTOMFIELD_V1 ||--o{ CUSTOMFIELDDATA_V1 : "FIELDID"
    TAG_V1 ||--o{ TAGLINK_V1 : "TAGID"

    ACCOUNTLIST_V1 {
        integer ACCOUNTID PK
        TEXT ACCOUNTNAME
        TEXT ACCOUNTTYPE
        TEXT ACCOUNTNUM
        TEXT STATUS
        TEXT NOTES
        TEXT HELDAT
        TEXT WEBSITE
        TEXT CONTACTINFO
        TEXT ACCESSINFO
        numeric INITIALBAL
        TEXT INITIALDATE
        TEXT FAVORITEACCT
        integer CURRENCYID FK
        integer STATEMENTLOCKED
        TEXT STATEMENTDATE
        numeric MINIMUMBALANCE
        numeric CREDITLIMIT
        numeric INTERESTRATE
        text PAYMENTDUEDATE
        numeric MINIMUMPAYMENT
    }

    ASSETS_V1 {
        integer ASSETID PK
        TEXT STARTDATE
        TEXT ASSETNAME
        TEXT ASSETSTATUS
        integer CURRENCYID FK
        TEXT VALUECHANGEMODE
        numeric VALUE
        TEXT VALUECHANGE
        TEXT NOTES
        numeric VALUECHANGERATE
        TEXT ASSETTYPE
    }

    BILLSDEPOSITS_V1 {
        integer BDID PK
        integer ACCOUNTID FK
        integer TOACCOUNTID
        integer PAYEEID FK
        TEXT TRANSCODE
        numeric TRANSAMOUNT
        TEXT STATUS
        TEXT TRANSACTIONNUMBER
        TEXT NOTES
        integer CATEGID FK
        TEXT TRANSDATE
        integer FOLLOWUPID
        numeric TOTRANSAMOUNT
        integer REPEATS
        TEXT NEXTOCCURRENCEDATE
        integer NUMOCCURRENCES
        integer COLOR
    }

    BUDGETSPLITTRANSACTIONS_V1 {
        integer SPLITTRANSID PK
        integer TRANSID FK
        integer CATEGID FK
        numeric SPLITTRANSAMOUNT
        TEXT NOTES
    }

    BUDGETTABLE_V1 {
        integer BUDGETENTRYID PK
        integer BUDGETYEARID FK
        integer CATEGID FK
        TEXT PERIOD
        numeric AMOUNT
        TEXT NOTES
        integer ACTIVE
    }

    BUDGETYEAR_V1 {
        integer BUDGETYEARID PK
        TEXT BUDGETYEARNAME
    }

    CATEGORY_V1 {
        integer CATEGID PK
        TEXT CATEGNAME
        integer ACTIVE
        integer PARENTID
    }

    CHECKINGACCOUNT_V1 {
        integer TRANSID PK
        integer ACCOUNTID FK
        integer TOACCOUNTID
        integer PAYEEID FK
        TEXT TRANSCODE
        numeric TRANSAMOUNT
        TEXT STATUS
        TEXT TRANSACTIONNUMBER
        TEXT NOTES
        integer CATEGID FK
        TEXT TRANSDATE
        TEXT LASTUPDATEDTIME
        TEXT DELETEDTIME
        integer FOLLOWUPID
        numeric TOTRANSAMOUNT
        integer COLOR
    }

    CURRENCYHISTORY_V1 {
        integer CURRHISTID PK
        integer CURRENCYID FK
        TEXT CURRDATE
        numeric CURRVALUE
        integer CURRUPDTYPE
    }

    CURRENCYFORMATS_V1 {
        integer CURRENCYID PK
        TEXT CURRENCYNAME
        TEXT PFX_SYMBOL
        TEXT SFX_SYMBOL
        TEXT DECIMAL_POINT
        TEXT GROUP_SEPARATOR
        TEXT UNIT_NAME
        TEXT CENT_NAME
        integer SCALE
        numeric BASECONVRATE
        TEXT CURRENCY_SYMBOL
        TEXT CURRENCY_TYPE
    }

    INFOTABLE_V1 {
        integer INFOID PK
        TEXT INFONAME
        TEXT INFOVALUE
    }

    PAYEE_V1 {
        integer PAYEEID PK
        TEXT PAYEENAME
        integer CATEGID FK
        TEXT NUMBER
        TEXT WEBSITE
        TEXT NOTES
        integer ACTIVE
        TEXT PATTERN
    }

    SPLITTRANSACTIONS_V1 {
        integer SPLITTRANSID PK
        integer TRANSID FK
        integer CATEGID FK
        numeric SPLITTRANSAMOUNT
        TEXT NOTES
    }

    STOCK_V1 {
        integer STOCKID PK
        integer HELDAT FK
        TEXT PURCHASEDATE
        TEXT STOCKNAME
        TEXT SYMBOL
        numeric NUMSHARES
        numeric PURCHASEPRICE
        TEXT NOTES
        numeric CURRENTPRICE
        numeric VALUE
        numeric COMMISSION
    }

    STOCKHISTORY_V1 {
        integer HISTID PK
        TEXT SYMBOL FK
        TEXT DATE
        numeric VALUE
        integer UPDTYPE
    }

    SETTING_V1 {
        integer SETTINGID PK
        TEXT SETTINGNAME
        TEXT SETTINGVALUE
    }

    REPORT_V1 {
        integer REPORTID PK
        TEXT REPORTNAME
        TEXT GROUPNAME
        integer ACTIVE
        TEXT SQLCONTENT
        TEXT LUACONTENT
        TEXT TEMPLATECONTENT
        TEXT DESCRIPTION
    }

    ATTACHMENT_V1 {
        integer ATTACHMENTID PK
        TEXT REFTYPE
        integer REFID
        TEXT DESCRIPTION
        TEXT FILENAME
    }

    USAGE_V1 {
        integer USAGEID PK
        TEXT USAGEDATE
        TEXT JSONCONTENT
    }

    CUSTOMFIELD_V1 {
        integer FIELDID PK
        TEXT REFTYPE
        TEXT DESCRIPTION
        TEXT TYPE
        TEXT PROPERTIES
    }

    CUSTOMFIELDDATA_V1 {
        integer FIELDATADID PK
        integer FIELDID FK
        integer REFID
        TEXT CONTENT
    }

    TRANSLINK_V1 {
        integer TRANSLINKID PK
        integer CHECKINGACCOUNTID FK
        TEXT LINKTYPE
        integer LINKRECORDID
    }

    SHAREINFO_V1 {
        integer SHAREINFOID PK
        integer CHECKINGACCOUNTID FK
        numeric SHARENUMBER
        numeric SHAREPRICE
        numeric SHARECOMMISSION
        TEXT SHARELOT
    }

    TAG_V1 {
        integer TAGID PK
        TEXT TAGNAME
        integer ACTIVE
    }

    TAGLINK_V1 {
        integer TAGLINKID PK
        TEXT REFTYPE
        integer REFID
        integer TAGID FK
    }
```

### Relations Not Implemented at SQL Level

These relations use text-based type fields instead of foreign keys, so the database cannot enforce them at the SQL level:

| Relation | Type Field | ID Field |
|----------|-----------|----------|
| `CUSTOMFIELD` → child records | `CUSTOMFIELD.REFTYPE` | `CUSTOMFIELDDATA.REFID` |
| `ATTACHMENT` → target record | `ATTACHMENT.REFTYPE` | `ATTACHMENT.REFID` |
| `CHECKINGACCOUNT` → linked asset/stock | `TRANSLINK.LINKTYPE` | `TRANSLINK.LINKRECORDID` |
| `TAG` → tagged record | `TAGLINK.REFTYPE` | `TAGLINK.REFID` |

## ER Diagram by Account Type

The full ER diagram above shows all relations. The following sub-diagrams break it down by account type, showing how different account types connect to transactions and related tables.

### Regular Accounts (Cash, Checking, Credit Card, Loan)

These accounts link to regular transactions (cash ledger) via `ACCOUNTLIST_V1.ACCOUNTID`:

```mermaid
erDiagram
    ACCOUNTLIST_V1 ||--o{ CHECKINGACCOUNT_V1 : "ACCOUNTID"
    ACCOUNTLIST_V1 ||--o{ BILLSDEPOSITS_V1 : "ACCOUNTID|TOACCOUNTID"
    CATEGORY_V1 ||--o{ CHECKINGACCOUNT_V1 : "CATEGID"
    PAYEE_V1 ||--o{ CHECKINGACCOUNT_V1 : "PAYEEID"
    CHECKINGACCOUNT_V1 ||--o{ SPLITTRANSACTIONS_V1 : "TRANSID"
    ATTACHMENT_V1 }|--|| CHECKINGACCOUNT_V1 : "REFID (linktype=transaction)"
```

#### Credit Card and Loan account semantics

Credit Card and Loan accounts use the same `CHECKINGACCOUNT_V1` ledger and
`TRANSCODE` values as Cash and Checking accounts. `ACCOUNTTYPE` describes the
account's role; it does not introduce a separate transaction table or a new
transaction code. Balances retain MMEX's signed account convention, so a
negative balance commonly represents an amount owed. A transfer from a bank
account to a Credit Card or Loan account is a transfer between accounts, not
income or expense by itself. Purchases and other withdrawals on a Credit Card
remain withdrawals on that account and can carry normal category/payee data.

`CREDITLIMIT`, `INTERESTRATE`, `PAYMENTDUEDATE`, and `MINIMUMPAYMENT` are
account-level metadata for credit and repayment context; they do not change
the ledger transaction shape. Reports should show liability balances with
their sign or clearly label the amount owed, and should keep payments/transfers
separate from spending to avoid counting debt repayment as new expense.

### Asset Accounts (Asset type)

Asset accounts (`ACCOUNTTYPE = 'Asset'`) track physical or valuable assets
(house, car, jewellery, etc.). Unlike other account types, assets are matched
to their account **by name** (`ASSETNAME` = `ACCOUNTNAME`, case-insensitive),
not by a foreign key column.

Transactions linked via `TRANSLINK_V1` serve two purposes:

* **Cost events** (Withdrawal / Deposit): adjust the asset's cost basis —
  e.g. maintenance, insurance, improvements, or partial disposal.
* **Manual revaluation** (self-transfer where `CHECKINGACCOUNTID == TOACCOUNTID`):
  directly sets the asset's market value to `TOTRANSAMOUNT`. This is how MMEX
  desktop lets users record an appraisal without affecting the cash ledger.

Between transaction dates, automatic revaluation is applied using
`VALUECHANGE` + `VALUECHANGERATE` with daily exponential compounding:
`value *= exp(±rate / 36500 × days)`.

```mermaid
erDiagram
    ACCOUNTLIST_V1 ||--o{ CHECKINGACCOUNT_V1 : "ACCOUNTID"
    ACCOUNTLIST_V1 ||..o{ ASSETS_V1 : "ASSETNAME=ACCOUNTNAME (name match)"
    CHECKINGACCOUNT_V1 ||--o{ TRANSLINK_V1 : "CHECKINGACCOUNTID"
    TRANSLINK_V1 }|--|| ASSETS_V1 : "LINKRECORDID (linktype=asset)"
    ATTACHMENT_V1 }|--|| ASSETS_V1 : "REFID (linktype=asset)"
```

The asset flow: `Account (name match) → Asset (ASSETS_V1)` + `Transaction → TRANSLINK_V1 → Asset`.
The pair `(balance.first, balance.second)` returned by `AssetModel::get_data_value()`
represents *(cost basis, current market value)* after applying all linked
transactions and exponential revaluation up to today.

### Investment Accounts (Investment type)

Investment accounts (`ACCOUNTTYPE = 'Investment'`) link to **both** regular transactions (cash ledger for deposits/withdrawals) and stock/investment data:

```mermaid
erDiagram
    ACCOUNTLIST_V1 ||--o{ STOCK_V1 : "HELDAT"
    ACCOUNTLIST_V1 ||--o{ CHECKINGACCOUNT_V1 : "ACCOUNTID"
    CHECKINGACCOUNT_V1 ||--o{ TRANSLINK_V1 : "CHECKINGACCOUNTID"
    TRANSLINK_V1 }|--|| STOCK_V1 : "LINKRECORDID (linktype=stock)"
    CHECKINGACCOUNT_V1 ||--o{ SHAREINFO_V1 : "CHECKINGACCOUNTID"
    STOCK_V1 ||--o{ STOCKHISTORY_V1 : "SYMBOL"
    ATTACHMENT_V1 }|--|| STOCK_V1 : "REFID (linktype=stock)"
```

The investment flow: `Account → Stock position (STOCK_V1)` + `Transaction → Share trade (SHAREINFO_V1)` via `TRANSLINK_V1`.

### Scheduled Transactions (Bills/Deposits)

Scheduled transactions can be linked to any account type, including Investment accounts for recurring dividends/deposits:

```mermaid
erDiagram
    ACCOUNTLIST_V1 ||--o{ BILLSDEPOSITS_V1 : "ACCOUNTID|TOACCOUNTID"
    CATEGORY_V1 ||--o{ BUDGETSPLITTRANSACTIONS_V1 : "CATEGID"
    PAYEE_V1 ||--o{ BILLSDEPOSITS_V1 : "PAYEEID"
    BILLSDEPOSITS_V1 ||--o{ BUDGETSPLITTRANSACTIONS_V1 : "TRANSID"
    ATTACHMENT_V1 }|--|| BILLSDEPOSITS_V1 : "REFID (linktype=scheduled)"
```

### Custom Fields & Tags

Custom fields and tags are polymorphic — they can link to transactions, scheduled transactions, stocks, or assets via text-based type fields:

```mermaid
erDiagram
    CUSTOMFIELD_V1 ||--o{ CUSTOMFIELDDATA_V1 : "FIELDID"
    TAG_V1 ||--o{ TAGLINK_V1 : "TAGID"
    CHECKINGACCOUNT_V1 ||--o{ TRANSLINK_V1 : "CHECKINGACCOUNTID"
    ATTACHMENT_V1 }|--|| CHECKINGACCOUNT_V1 : "REFID"
    ATTACHMENT_V1 }|--|| STOCK_V1 : "REFID"
    ATTACHMENT_V1 }|--|| ASSETS_V1 : "REFID"
```

## MMEX Stock v2 Changes

MMEX Stock v2 introduces significant changes to investment account management:

* **Deprecation of Shares Account**: Replaced by Cash Ledger within each Investment Account. Historical Share Accounts remain for backward compatibility.
* **Buy/Sell Transactions**: Stock trades now use explicit Buy and Sell transaction codes, while cash movements are recorded as Withdrawals and Deposits in the Cash Ledger.
* **Deductible Commission Splits**: Commission fees are properly tracked per transaction via `STOCK_V1.COMMISSION` and `SHAREINFO_V1.SHARECOMMISSION`, enabling accurate cost basis calculation.
* **LOT-based Trade Tracking**: Each transaction can be linked to a specific lot via `SHAREINFO_V1.SHARELOT`, supporting FIFO/LIFO strategies and precise capital gains reporting.
* **Refined Transfer Concept**: Position trades now directly update the Cash Ledger with actual values.

For details, see [MMEX Blog: Stock v2 Preview](https://moneymanagerex.org/blog/mmex-stock-v2-preview-and-changes/).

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
