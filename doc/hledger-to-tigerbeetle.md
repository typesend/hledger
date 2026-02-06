# Mapping hledger's Chart of Accounts to TigerBeetle

This document explores how to borrow from [hledger](https://hledger.org)'s well-structured
chart of accounts templates to define accounts in [TigerBeetle](https://tigerbeetle.com),
a high-performance double-entry financial accounting database.

## Background

hledger is a plain-text double-entry accounting system with a mature set of account
templates covering personal finance, business, multi-currency, and internationalized
use cases. TigerBeetle is a purpose-built financial transactions database that enforces
double-entry bookkeeping at the storage layer. The two systems share the same fundamental
accounting model but represent it very differently.

## hledger's Account Templates

hledger ships several sample charts of accounts in its `examples/` directory:

| File | Description |
|---|---|
| `examples/templates/basic/accounts.journal` | Recommended starter — modular files for accounts, commodities, payees |
| `examples/quickstart.journal` | Minimal starter with typed accounts |
| `examples/sample.journal` | Classic demo with basic hierarchy |
| `examples/bcexample.hledger` | Detailed US-style accounts (from Beancount) |
| `examples/multicurrency.journal` | Multi-currency with equity conversion accounts |
| `examples/i18n/` | Same chart translated into 13 languages |

### hledger Basic Template

From `examples/templates/basic/accounts.journal`:

```
account assets            ; type:A
account liabilities       ; type:L
account equity            ; type:E
account revenues          ; type:R
account expenses          ; type:X

account assets:checking
account assets:receivable

account liabilities:credit card
account liabilities:payable

account revenues:gifts
account revenues:salary

account expenses:food
account expenses:gifts
account expenses:home
account expenses:misc
account expenses:online services
account expenses:personal care
account expenses:phone
account expenses:recreation
account expenses:transport
account expenses:travel
account expenses:utilities
```

### hledger Quickstart Template

From `examples/quickstart.journal`:

```
account assets                   ; type:A
account assets:bank              ; type:C  (Cash subtype)
account assets:bank:checking
account assets:bank:savings
account assets:cash              ; type:C

account liabilities              ; type:L
account liabilities:credit card

account equity                   ; type:E
account equity:conversion        ; type:V  (Conversion subtype)
account equity:opening/closing

account income                   ; type:R
account income:salary
account income:gifts

account expenses                 ; type:X
account expenses:rent
account expenses:food
account expenses:gifts
```

## TigerBeetle's Account Model

TigerBeetle has exactly two entities: **Accounts** and **Transfers**, both 128 bytes.

### Relevant Account Fields

| Field | Type | Purpose |
|---|---|---|
| `id` | `uint128` | Unique account identifier (cluster-wide) |
| `ledger` | `uint32` | Partitions by currency/asset (e.g., 840 = USD, 978 = EUR) |
| `code` | `uint16` | User-defined category enum — your chart of accounts key |
| `flags` | `uint16` | Account behavior (debit-normal vs credit-normal, etc.) |
| `user_data_128` | `uint128` | Indexed metadata (e.g., parent account, entity reference) |
| `user_data_64` | `uint64` | Indexed metadata |
| `user_data_32` | `uint32` | Indexed metadata |

TigerBeetle tracks four running totals per account: `debits_pending`, `debits_posted`,
`credits_pending`, `credits_posted`. Your application computes the balance as the
difference, depending on the account type.

## Mapping Account Types

hledger's five account types map directly to TigerBeetle's account flags:

| hledger Type | Normal Balance | TB Flag | TB Balance Formula |
|---|---|---|---|
| `A` (Asset) | Debit | `credits_must_not_exceed_debits` | `debits_posted - credits_posted` |
| `X` (Expense) | Debit | `credits_must_not_exceed_debits` | `debits_posted - credits_posted` |
| `L` (Liability) | Credit | `debits_must_not_exceed_credits` | `credits_posted - debits_posted` |
| `E` (Equity) | Credit | `debits_must_not_exceed_credits` | `credits_posted - debits_posted` |
| `R` (Revenue) | Credit | `debits_must_not_exceed_credits` | `credits_posted - debits_posted` |

hledger's subtypes also have natural mappings:
- `C` (Cash) — an Asset account; same flag as Asset, useful to tag in your control plane
- `V` (Conversion) — an Equity account used for currency exchange; maps to the
  exchange-account pattern in TigerBeetle's cross-ledger linked transfers

## Proposed Code Numbering Scheme

TigerBeetle's `code` field (`uint16`, range 1–65535) encodes your chart of accounts
category. Here is a suggested mapping based on hledger's basic template:

```
Code   hledger Account               Type   TB Flag
-----  ----------------------------  ----   --------------------------------
1000   assets                        A      credits_must_not_exceed_debits
1100   assets:checking               A      credits_must_not_exceed_debits
1200   assets:receivable             A      credits_must_not_exceed_debits
1300   assets:bank:savings           A      credits_must_not_exceed_debits
1400   assets:cash                   A      credits_must_not_exceed_debits

2000   liabilities                   L      debits_must_not_exceed_credits
2100   liabilities:credit card       L      debits_must_not_exceed_credits
2200   liabilities:payable           L      debits_must_not_exceed_credits

3000   equity                        E      debits_must_not_exceed_credits
3100   equity:conversion             E      debits_must_not_exceed_credits
3200   equity:opening/closing        E      debits_must_not_exceed_credits

4000   revenues                      R      debits_must_not_exceed_credits
4100   revenues:salary               R      debits_must_not_exceed_credits
4200   revenues:gifts                R      debits_must_not_exceed_credits

5000   expenses                      X      credits_must_not_exceed_debits
5100   expenses:food                 X      credits_must_not_exceed_debits
5200   expenses:gifts                X      credits_must_not_exceed_debits
5300   expenses:home                 X      credits_must_not_exceed_debits
5400   expenses:misc                 X      credits_must_not_exceed_debits
5500   expenses:online services      X      credits_must_not_exceed_debits
5600   expenses:personal care        X      credits_must_not_exceed_debits
5700   expenses:phone                X      credits_must_not_exceed_debits
5800   expenses:recreation           X      credits_must_not_exceed_debits
5900   expenses:transport            X      credits_must_not_exceed_debits
5910   expenses:travel               X      credits_must_not_exceed_debits
5920   expenses:utilities            X      credits_must_not_exceed_debits
```

Leave gaps between codes for future accounts. The numbering convention
(1xxx=assets, 2xxx=liabilities, etc.) follows standard accounting practice and
makes the `code` field self-documenting.

## Mapping Transactions

hledger transactions can have multiple postings. TigerBeetle transfers are
one-debit-one-credit. Multi-posting transactions become atomically **linked** transfers.

### Example: Opening Balances

hledger:
```
2023-01-01 opening balances
    assets:bank:checking        $1000
    assets:bank:savings         $2000
    assets:cash                  $100
    liabilities:credit card      $-50
    equity:opening/closing     $-3050
```

TigerBeetle (4 linked transfers):
```
Transfer 1: debit=assets:checking,     credit=equity:opening/closing, amount=1000, flags=linked
Transfer 2: debit=assets:savings,      credit=equity:opening/closing, amount=2000, flags=linked
Transfer 3: debit=assets:cash,         credit=equity:opening/closing, amount=100,  flags=linked
Transfer 4: debit=equity:opening/closing, credit=liabilities:credit card, amount=50
```

All four succeed or fail atomically.

### Example: Salary Deposit

hledger:
```
2023-02-01 GOODWORKS CORP
    assets:bank:checking       $1000
    income:salary
```

TigerBeetle (single transfer):
```
Transfer: debit=assets:checking, credit=income:salary, amount=1000
```

### Example: Split Purchase

hledger:
```
2023-02-15 grocery store
    expenses:food          $30
    expenses:home          $20
    assets:checking
```

TigerBeetle (2 linked transfers):
```
Transfer 1: debit=expenses:food, credit=assets:checking, amount=30, flags=linked
Transfer 2: debit=expenses:home, credit=assets:checking, amount=20
```

## Architecture: Two-Layer Design

TigerBeetle is intentionally minimal — it stores only numeric IDs, codes, and balances.
Human-readable metadata lives elsewhere. The recommended architecture:

### Control-Plane Database (PostgreSQL, SQLite, etc.)

Stores the full chart of accounts with rich metadata:
- Account names and descriptions (from hledger templates)
- Parent-child hierarchy (hledger's colon-separated tree structure)
- Display ordering
- Account type labels
- Internationalized names (from hledger's `examples/i18n/`)
- Payee and commodity declarations

### TigerBeetle (Data Plane)

Stores accounts and transfers with numeric references:
- `code` links to the chart of accounts in your control plane
- `ledger` encodes currency (e.g., 840 for USD)
- `user_data_*` fields link to external entities (users, invoices, etc.)
- Balances are computed from cumulative debits/credits

## Key Differences to Be Aware Of

| Concern | hledger | TigerBeetle |
|---|---|---|
| Account names | Free-form text with `:` hierarchy | Numeric `code` + `id`; names in app layer |
| Hierarchy | Built-in parent-child via `:` | Application-side only |
| Multi-posting txns | Native (2+ postings per transaction) | Atomic linked transfers (1 debit + 1 credit each) |
| Currency | Per-amount commodity | Per-account `ledger` field; cross-currency via linked transfers |
| Mutability | Accounts and transactions are editable text | Accounts and transfers are immutable once created |
| Amounts | Signed decimals (255-digit precision) | Unsigned integers; use a fixed-point convention (e.g., cents) |
| Balance assertions | Supported in journal syntax | Enforced structurally via flags |

## Multi-Currency Considerations

hledger handles multi-currency with per-amount commodities and an `equity:conversion`
account. TigerBeetle uses separate `ledger` values per currency, with cross-ledger
transfers accomplished via atomically linked transfer pairs through exchange accounts.

Example — converting $100 USD to EUR at 0.92:

```
Transfer 1: debit=assets:checking:usd, credit=equity:conversion:usd, amount=10000, ledger=840, flags=linked
Transfer 2: debit=equity:conversion:eur, credit=assets:checking:eur, amount=9200,  ledger=978
```

This mirrors hledger's `equity:conversion` pattern.

## Internationalization

hledger's `examples/i18n/` directory provides account name translations in 13 languages
(English, French, German, Spanish, Japanese, Korean, Danish, Norwegian, Portuguese,
Swedish, Vietnamese, Chinese, Arabic). These can be stored in your control-plane database
to provide localized account names while TigerBeetle stores only the numeric codes.

## References

- [hledger documentation](https://hledger.org)
- [hledger account types](https://hledger.org/hledger.html#account-types)
- [TigerBeetle documentation](https://docs.tigerbeetle.com)
- [TigerBeetle account reference](https://docs.tigerbeetle.com/reference/account/)
- [TigerBeetle data modeling](https://docs.tigerbeetle.com/coding/data-modeling/)
- [TigerBeetle financial accounting](https://docs.tigerbeetle.com/coding/financial-accounting/)
