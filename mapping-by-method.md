# Method and path mapping reference

Every REST method and path of the canonical API, the SOAP operation it calls, and how each field maps.
Rule IDs (M-IN, M-MONEY, M-DATE, M-ENUM, M-SIGN, M-MASK, M-NULL, M-ARRAY) are defined at the end.
All SOAP calls use namespace `http://legacybank.example.com/core/v1`, document/literal wrapped:
one `<tns:{Operation}Request>` element whose children follow the WSDL order.
All expected values below were checked against real responses of the legacy mock (see `fixtures/`).

## Index

| # | REST call | operationId | SOAP operation | Connection (role) | Success |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /customers` | listCustomers | `GetCustomers` | `legacy_reader` (reader) | 200 |
| 2 | `GET /customers/{customerId}` | getCustomer | `GetCustomer` | `legacy_reader` (reader) | 200 |
| 3 | `GET /customers/{customerId}/accounts` | listCustomerAccounts | `ListCustomerAccounts` | `legacy_reader` | 200 |
| 4 | `GET /accounts/{accountId}` | getAccount | `GetAccount` | `legacy_reader` | 200 |
| 5 | `GET /accounts/{accountId}/balance` | getAccountBalance | `GetAccountBalance` | `legacy_reader` | 200 |
| 6 | `GET /accounts/{accountId}/transactions` | listAccountTransactions | `GetTransactionHistory` | `legacy_reader` | 200 |
| 7 | `POST /transfers` | createTransfer | `TransferFunds` | `legacy_teller` (teller) | 201 |

Every other method and path combination is not part of the API (see "Not exposed" at the end).

---

## 1. GET /customers -> GetCustomers

| REST input | SOAP element | Rule |
| --- | --- | --- |
| query `limit` (default 25) | `MaxRows` | M-IN (1 to 100). Always send it: without `MaxRows` the core returns every customer |
| query `offset` (default 0) | `Offset` | M-IN (0 or more) |

Each item maps exactly like operation 2 (getCustomer), from `Customers/Customer/...`; loop over the repeating element (M-ARRAY).
The tax ID is masked by M-MASK whatever the role (the teller role receives full SSNs).
A customer without `AddrLine1` gives `address.line1` = null and keeps the other address fields (M-NULL); this occurs in the generated data.

| Canonical `page` field | SOAP source | Rule |
| --- | --- | --- |
| `limit`, `offset` | echo of the request | none |
| `total` | `TotalCount` | none |
| `hasMore` | `Offset + Count < TotalCount` | none |

An offset past the end is a success with `items: []`. The core pages exactly, in a stable order.
Errors: the core's RespCode 12 (invalid `MaxRows` or `Offset`) -> 400 `VALIDATION_ERROR`; copy its `Errors/Error` list into `errors[]`, renaming `MaxRows` to `limit` and `Offset` to `offset`. M-IN normally prevents this. There is no "not found" case.
This call returns personal data of every customer, hence the `customers:read` scope. Do not expose it as an agent tool in the AI demo.

## 2. GET /customers/{customerId} -> GetCustomer

| REST input | SOAP element | Rule |
| --- | --- | --- |
| path `customerId` | `CustId` | M-IN (`^C[0-9]{4,}$`) |

| Canonical response field | SOAP source (`Customer/...`) | Rule |
| --- | --- | --- |
| `customerId` | `CustId` | none |
| `firstName` | `FirstName` | none |
| `lastName` | `LastName` | none |
| `dateOfBirth` | `DOB` | M-DATE, M-NULL |
| `email` | `Email` | M-NULL |
| `phone` | `Phone` | M-NULL |
| `taxIdMasked` | `SSN` | M-MASK (always, also for the teller role) |
| `address.line1` / `city` / `state` / `postalCode` | `AddrLine1` / `City` / `State` / `Zip` | M-NULL |

Errors: RespCode 15 -> 404 `CUSTOMER_NOT_FOUND`.

## 3. GET /customers/{customerId}/accounts -> ListCustomerAccounts

| REST input | SOAP element | Rule |
| --- | --- | --- |
| path `customerId` | `CustId` | M-IN |
| query `limit`, `offset` | not sent; applied by Fusion to the result | see below |

| Canonical `items[]` field | SOAP source (`Accounts/Account/...`) | Rule |
| --- | --- | --- |
| `accountId` | `AcctNum` | none |
| `accountNumberMasked` | `AcctNum` | M-MASK |
| `customerId` | response-level `CustId` | none |
| `type` | `AcctType` | M-ENUM |
| `status` | `Status` | M-ENUM |
| `currentBalance` | `CurrBalCents` | M-MONEY out |
| `availableBalance` | `AvailBalCents` | M-MONEY out |
| `openedDate` | `OpenDate` | M-DATE |

Paging: `items` = accounts from position `offset` for `limit` entries; `page.hasMore` = total count > `offset + limit`.
Loop over repeating `Account` (M-ARRAY). No accounts -> `items: []`.
Errors: 15 -> 404 `CUSTOMER_NOT_FOUND`.

## 4. GET /accounts/{accountId} -> GetAccount

| REST input | SOAP element | Rule |
| --- | --- | --- |
| path `accountId` | `AcctNum` | M-IN (`^[0-9]{6,17}$`) |

Response fields map exactly like one item of operation 3, from `Account/...`, except `customerId` <- `Account/CustId`.
Use one shared mapping step for operations 3 and 4.
Errors: 14 -> 404 `ACCOUNT_NOT_FOUND`.

## 5. GET /accounts/{accountId}/balance -> GetAccountBalance

| REST input | SOAP element | Rule |
| --- | --- | --- |
| path `accountId` | `AcctNum` | M-IN |

| Canonical response field | SOAP source | Rule |
| --- | --- | --- |
| `accountId` | `AcctNum` | none |
| `currentBalance` | `CurrBalCents` | M-MONEY out |
| `availableBalance` | `AvailBalCents` | M-MONEY out |
| `asOfDate` | `AsOfDate` | M-DATE |

`AcctType` and `Status` are returned by the core but not part of the canonical `Balance`.
Errors: 14 -> 404 `ACCOUNT_NOT_FOUND`.

## 6. GET /accounts/{accountId}/transactions -> GetTransactionHistory

| REST input | SOAP element | Rule |
| --- | --- | --- |
| path `accountId` | `AcctNum` | M-IN |
| query `from` | `FromDate` | M-DATE; omit when absent |
| query `to` | `ToDate` | M-DATE; omit when absent |
| computed | `MaxRows` = min(`offset + limit + 1`, 100); always send | see below |

The core returns newest first, has no offset, defaults `MaxRows` to 10 and caps it at 100.
Reject `offset + limit > 100` with 400 before calling the core (M-IN).

| Canonical `items[]` field | SOAP source (`Transactions/Transaction/...`) | Rule |
| --- | --- | --- |
| `transactionId` | `TxnId` | none |
| `accountId` | response-level `AcctNum` | none |
| `postedDate` | `PostDate` | M-DATE |
| `type` | `TxnType` | M-ENUM |
| `direction` | `DrCrInd` | M-ENUM |
| `amount` | `AmtCents`, signed by `DrCrInd` | M-SIGN, M-MONEY out |
| `balanceAfter` | `RunBalCents` (running balance, do not negate) | M-MONEY out |
| `description` | `Descr` | none |
| `merchantName` | none | M-NULL (always null for the legacy core) |

Paging: keep the core's order; `items` = rows from `offset` for `limit` entries; `page.hasMore` = the core returned more than `offset + limit` rows.
Checks: first row's `balanceAfter` = account `currentBalance`; row N `balanceAfter` = row N+1 `balanceAfter` + row N `amount`. Never sort by transaction ID.
No rows -> `items: []`, `hasMore: false`. Errors: 14 -> 404 `ACCOUNT_NOT_FOUND`.

## 7. POST /transfers -> TransferFunds

| REST input | SOAP element | Rule |
| --- | --- | --- |
| body `fromAccountId` | `FromAcct` | M-IN |
| body `toAccountId` | `ToAcct` | M-IN |
| body `amount.amount`, `amount.currency` | `AmtCents` | M-IN (USD, > 0, max 2 decimals), M-MONEY in |
| body `memo` | `Memo` | M-IN (max 30 chars; the core silently truncates); omit when null or empty |

| Canonical response field (201) | Source | Rule |
| --- | --- | --- |
| `transferId` | `ConfirmNum` | none |
| `status` | constant `COMPLETED` | none |
| `fromAccountId`, `toAccountId`, `amount`, `memo` | copied from the request | none |
| `postedDate` | `PostDate` | M-DATE |
| `fromAccountBalanceAfter` | `FromAcctNewBalCents` | M-MONEY out |
| `toAccountBalanceAfter` | `ToAcctNewBalCents` | M-MONEY out |

The core checks in this order: 13 invalid amount (422 `INVALID_AMOUNT`), 14 an account is unknown (404 `ACCOUNT_NOT_FOUND`),
12 same account (400 `VALIDATION_ERROR`), 62 an account is frozen or closed (422 `ACCOUNT_RESTRICTED`),
51 amount above the source's available balance (422 `INSUFFICIENT_FUNDS`).
Do not retry automatically: there is no idempotency key, so a retry posts a second transfer. After a timeout, return 503 saying the outcome is unknown.

---

## Errors shared by all seven calls

| Legacy outcome | HTTP | `errorCode` |
| --- | --- | --- |
| RespCode 12 | 400 | `VALIDATION_ERROR` |
| RespCode 13 | 422 | `INVALID_AMOUNT` |
| RespCode 14 | 404 | `ACCOUNT_NOT_FOUND` |
| RespCode 15 | 404 | `CUSTOMER_NOT_FOUND` |
| RespCode 51 | 422 | `INSUFFICIENT_FUNDS` |
| RespCode 62 | 422 | `ACCOUNT_RESTRICTED` |
| RespCode 16, 17, 63 or unknown | 502 | `BACKEND_ERROR` |
| SOAP fault (HTTP 401, 403, 500) | 502 | `BACKEND_ERROR` |
| Timeout, connection refused | 503 | `BACKEND_UNAVAILABLE` |
| Failed M-IN validation | 400 | `VALIDATION_ERROR` with `errors[]` |

The core returns HTTP 200 for business errors, so always check `RespCode`. Problems are `application/problem+json`; never copy `RespCode`, `RespMsg` or fault text into the response.

## Not exposed

The canonical API has exactly the seven calls above. Everything else is out of scope:

| Combination | Handling |
| --- | --- |
| Other methods on these paths (PUT, PATCH, DELETE; POST on the GET paths; GET on `/transfers`) | Not in the OpenAPI spec. Configure the gateway or Fusion to answer 405 (not specified or tested here). |
| Unknown paths | 404 from the gateway or Fusion. |
| Legacy operations `CreateCustomer`, `UpdateCustomer`, `DeleteCustomer`, `CreateAccount`, `UpdateAccount`, `DeleteAccount`, `CreateTransaction`, `UpdateTransaction`, `DeleteTransaction`, `GetTransaction` | Not mapped. They need the admin role and are not part of the demo flow. |

## Rule definitions

| Rule | Meaning |
| --- | --- |
| M-IN | Validate the request before any SOAP call: patterns, `limit` 1-100 (also for `GET /customers`), `offset` >= 0, `offset + limit` <= 100 for transactions, currency USD, amount > 0 with <= 2 decimals, memo <= 30 characters |
| M-MONEY out | cents / 100 as a decimal number, currency constant `USD` (`254312` -> `2543.12`) |
| M-MONEY in | amount x 100, rounded to a whole number (`19.99` -> `1999`; plain multiplication gives 1998.9999999999998) |
| M-SIGN | amount negative for `DrCrInd` D, positive for C |
| M-DATE | `YYYYMMDD` <-> `YYYY-MM-DD` |
| M-ENUM | `CHK/SAV` -> `CHECKING/SAVINGS`; `A/C/F` -> `ACTIVE/CLOSED/FROZEN`; `D/C` -> `DEBIT/CREDIT`; `DEP/WDL/XFR/FEE/POS/ACH/ADJ` -> `DEPOSIT/WITHDRAWAL/TRANSFER/FEE/CARD_PURCHASE/ACH/ADJUSTMENT` |
| M-MASK | account number: `*` for all but the last 4 characters; SSN: `***-**-` + last 4 digits |
| M-NULL | an absent optional element becomes `null` |
| M-ARRAY | repeating elements (`Account`, `Transaction`) always become JSON arrays, also for 0 or 1 items |
