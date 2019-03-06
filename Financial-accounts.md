The RZZT website stores the Company's accounting data, processes it, and generates the balance sheets, income statements and ledgers. It is a one-stop shop in terms of storing, processing and publishing the accounts.

Because accounting is inherently complex, the website stores and processes data in different ways. Accounting data is stored in a number of locations. It is best to understand how the system works as a whole before making what may seem to be minor changes.

## The accounting data

The most important directory for the accounting system is the `_data` directory. While this directory can be used for any data files that need to be accessed, one file and one directory are required for the accounts:

- `website/_data/accounts.yaml`
- `website/_data/accounts_journal`

`accounts.yaml` stores all the configuration data for the accounts: the business name, business information, functional currency, list of accounts, and list of currencies.

`accounts_journal` contains files in YAML format that records the date, description and values of every transaction the Company has made and ever will make.

## Account configuration file

As stated, the `accounts.yaml` file is the configuration file for the accounts. It is written in YAML format:

```
business_name: RZZT CIC
business_information:
  - UK company number 10951485
functional_currency: USD
accounts:
  - type: Assets
    list:
      - Asset account
  - type: Liabilities
    list:
      - Liability account
  - type: Income
    list:
      - Income account
  - type: Expenses
    list:
      - Expense account
currencies:
  - name: United States Dollars
    code: USD
    symbol: $
```

Much of this is self-explanatory:

- The business name is the name of the Company which, for the foreseeable future, will be 'RZZT CIC'.
- Each item in the `business_information` list will be a separate line in the account header.
- The `functional_currency` takes the ISO 4217 currency code for the currency in which the accounts are kept, and maps this to the corresponding currency in the `currencies` list.
- The `currencies` list stores the name, code and symbol of each supported currency. Currently accounts can only be in one currency, but there are plans to support currency conversion in the future.

The list of accounts is also reasonably self-explanatory. Accounts are grouped by type, either `Assets`, `Liabilities`, `Income` and `Expenses`:

- asset accounts are for cash and property the Company owns;
- liability accounts are for debts owed by the Company;
- income accounts are for revenue; and
- expense accounts are for expenditure.

## Journal entries

As stated, the `accounts_journal` directory stores the accounting journal files --- the records of daily transactions. They use the filename format: `YYYY-MM-DD-file-name.yaml`. It is important, both legally and technically, that files are stored by date.

Each file is written in YAML format:

```
date: YYYY-MM-DD
narration: "Description of transaction"
debit:
  - account: account to be debited
    amount: ###.##
credit:
  - account: account to be credited
    amount: ###.##
note: "Note for transaction"
```

The `date` is the date of the transaction and the `narration` is a brief description of the transaction, such as `narration: "Wages"`. A `note` may also be included to provide additional detail on the transaction.

In accordance with the principles of double-entry bookkeeping, each journal entry must record at least one debit and at least one credit, as illustrated in the example above. The `account` must be _exactly_ the same as the account listed in the `accounts.yaml` configuration file. For example, suppose we have two accounts set up in the `accounts.yaml` file:

```
accounts:
  - type: Assets
    list:
      - Cash
  - type: Liabilities
    list:
      - Accounts payable
```

In this example, the 'Cash' account is simply a source of funds (it could be cash on hand or money stored in a bank account or PayPal account), and 'Accounts payable' are outstanding invoices that the Company must pay.

If the Company has outstanding bills of $500 in its 'Accounts payable' account and wishes to pay them from its 'Cash' account, the journal entry would include:

```
debit:
  - account: Accounts payable
    amount: 500.00
credit:
  - account: Cash
    amount: 500.00
```

Multiple accounts can be credited or debited in a single transaction, but the total number of debits must _always_ equal the total number of credits for the transaction to be 'balanced':

```
debit:
  - account: Patreon
    amount: 101.76
  - account: Patreon fees
    amount: 8.24
credit:
  - account: Patreon contributions
    amount: 110.00
```

In this instance, 'Patreon' is an asset account (it stores money), 'Patreon fees' is an expense account and 'Patreon contributions' is an income account. This transaction records that $110.00 was received in income via Patreon, $8.24 was spent on fees, and $101.76 was retained by the Company. The total debits are equal to the total credits.

## Crediting and debiting accounts

Assets are either debited or credited when they increase or decrease:

| Account type | Increase | Decrease |
| ------------ | -------- | -------- |
| Asset        | Debit    | Credit   |
| Liability    | Credit   | Debit    |
| Income       | Credit   | Debit    |
| Expense      | Debit    | Credit   |

This makes it possible to increase or decrease two accounts in the same transaction, or increase one account and decrease another in the same transaction:

- Income received by the Company will:
  - credit (increase) an income account; and
  - debit (increase) an asset account.
- Expenses incurred by the Company will debit (increase) an expense account and either:
  - credit (decrease) an asset account if paid immediately; or
  - credit (increase) a liability account if unpaid.
- Assets sold for their book value will:
  - credit (decrease) one asset account; and
  - debit (increase) another asset account.
- Assets sold for below their book value will:
  - credit (decrease) one asset account by the book value;
  - debit (increase) another asset account by the sale price; and
  - debit (increase) an expense account by the loss.
- Assets sold for above their book value will:
  - credit (decrease) one asset account by the book value;
  - debit (increase) another asset account by the sale price;
  - credit (increase) an income expense by the profit.
- Liabilities paid will:
  - credit (decrease) an asset account; and
  - debit (increase) a liability account.

## Balance sheets and income statements

There are two types of financial summaries: balance sheets and income statements.

A _balance sheet_ is a list of asset and liability accounts, their total values, and the total assets less the total liabilities. It essentially reflects the value of the Company by showing what the Company has and what it owes, and what would be left if the Company paid all of its debts.

An _income statement_ is a list of income and expense accounts, their total values, and the total income less the total expenses. It essentially reflects the Company's cashflow by showing what the Company has received and what is has spent, and whether it is spending more than it earns.

The **Summary of Accounts** shows the _most current_ balance sheet and lifetime income statement. It can be viewed at [rzzt.io/accounts/summary-of-accounts.html](https://rzzt.io/accounts/summary-of-accounts.html). This is generated automatically and there should be no need to make modifications to the source files.

It is also possible to generate historic balance sheets and income statements for specific periods. This is useful for reporting purposes because accounts must be filed on a yearly basis, while accounts must always be kept up-to-date.

## Creating a balance sheet

A balance sheet can be made by creating a Markdown file in the `_balance-sheets` directory of the website:

```
website/_balance-sheets/YYYY-MM-DD-balance-sheet.markdown
```

Here `YYYY-MM-DD` refers to the year, month and day that the balance sheet reflects. It does not affect the content, but is helpful for record-keeping.

In the file, include the below YAML frontmatter. No other content is required.

```
---
layout: balance-sheet
title: Balance Sheet
date: YYYY-MM-DD
---
```

This will produce a balance sheet at `rzzt.io/balance-sheets/YYYY-MM-DD-balance-sheet.html' that shows the Company's assets and liabilities at the date specified. All balance sheets can be viewed at [rzzt.io/accounts/balance-sheets.html](https://rzzt.io/accounts/balance-sheets.html).

## Creating an income statement

An income statement can be made by creating a Markdown file in the `_income-statements` directory of the website:

```
website/_income-statements/YYYY-MM-DD-income-statement.markdown
```

Here, `YYYY-MM-DD` refers to the year, month and day of the end of the income statement period. It does not affect the content, but is helpful for record-keeping.

Income statements could be prepared both quarterly and annually, so different file names could help to differentiate at a glance:

- `YYYY-MM-DD-quarterly-income-statement.markdown`
- `YYYY-MM-DD-annual-income-statement.markdown`

In the file, include the below YAML frontmatter. No other content is required.

```
---
layout: income-statement
title: Income Statement
from: YYYY-MM-DD
to: YYYY-MM-DD
---
```

The period that the income statement covers can be set using `from: YYYY-MM-DD` (the starting date of the period) and `to: YYYY-MM-DD` (the end date of the period). If a starting date is not specified the income statement will begin at the very first transaction, and if an end date is not specified the income statement will end at the current date.

## Ledgers

Ledgers are records that display the Company's lifetime transactions. There is a _general_ ledger, showing every transaction and the associated debits and credits, and a _subsidiary_ ledger for each account showing every credit and debit made to the account.

The general ledger is produced automatically and can be viewed at [rzzt.io/accounts/ledgers/general-ledger.html](https://rzzt.io/accounts/ledgers/general-ledger.html). It compares the credits and debits of every transactions and determines if they are equal or not. If equal, they are marked as 'balanced'; if unequal, they are marked as 'unbalanced' and should be reviewed.

The subsidiary ledgers are also produced automatically, and can be accessed by clicking on the relevant account in the Summary of Accounts, a balance sheet or an income statement.

However, if a new account is made in the `accounts.yaml` configuration file (see above), a new subsidiary ledger must be made for that account. Subsidiary ledger source files are Markdown files organised by account type:

- `website/accounts/ledgers/assets/account-name.markdown`
- `website/accounts/ledgers/expenses/account-name.markdown`
- `website/accounts/ledgers/income/account-name.markdown`
- `website/accounts/ledgers/liabilities/account-name.markdown`

In the file, include the below YAML frontmatter. No other content is required.

```
---
layout: subsidiary-ledger
title: "Account name"
type: "Account type"
---
```