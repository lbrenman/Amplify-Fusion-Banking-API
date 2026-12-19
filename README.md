# Fusion Bank API Notes

Example of an Amplify Fusion API and MCP Server for modernization of a [SOAP Bank backend](https://github.com/lbrenman/nodejs-bank-mock-backend). Intended as a demonstration of the value of Axway Amplify for helping to modernize legacy platforms without a rip-and-replace. APIs handle mapping and authorization and optionally use AI for data enrichment. MCP Server leverages the same services used by the APIs.

![image](images/architecture.png)

Currently implements the following methods
  * GET /customers
  * GET /customers/{customerId}
  * GET /customers/{customerId}/accounts
  * GET /account/{accountId}
  * GET /account/{accountId}/balance
  * GET /account/{accountId}/transasctions


> Note: POST /transfer is WIP

Features
* Includes the following:
  * Fusion roject export
  * Postman collection
  * Sample web app for the API
  * Sample chat web app for the MCP Server
* Uses Keycloak OAuth 2 Authcode + PKCE for determing role (realm role) and customerId (attribute) from the JWT token
  * Can also use API Key Authorization with Cross Ref lookup table for mapping key to user/admin. This can be used for MCP clients that don'e support OAuth2 and for when you need a service account role
* Uses *bankadmin* and *bankcustomer* keycloak realm roles for authorization
  * Currently not using scopes as described in the mapping doc
* Implements 90% of the mapping doc
* Insights API with some lightweight AI enhanced methods to demonstrate bow easy it is to add AI to your Fusion flows
  * Insights API leverages Athropic LLM

## Files

* LegacyBankModernization.zip - Fusion project export
* openapi.yaml - Fusion API OpenAPI spec for main API
* canonical-insights-api.fusion.openapi.yaml - Fusion API OpenAPI spec for extra insights API based on LLM
* demo-bank-canonical-api.postman_collection.json - Postman collection for main API
* insights-api.postman_collection.json - Postman collection for insights (AI) API
* mapping-by-method.md - Mapping doc to map data from backend SOAP calls
* frontend_webapp.html - Web app for Fusion API
* chat-webapp.openapi.yaml - MCP Client Web app server implemented as a Fusion API
* mcp_chat_webapp.html - MCP Client Web app HTML
* README.md - This file

## Authentication/Authorization

The APIs and MCP Server use the same authentication, OAuth2 Authcode + PKCE with Realm Roles *bankadmin* and *bankcustomer* assigned to users. Also, *bankcustomer* users should have a *customerId* attribute with their customer Id populated and available in the jwt token.

Fusion, together with the OAuth2 server authenticate the user using Authcode + PKCE if a valid clientId is provided and a valid user logs in.

Fusion parses the jwt token and extracts the role and customerId to autorize the user's operations.

![image](images/oauth2-pkce-client-1.png)
![image](images/oauth2-pkce-client-2.png)
![image](images/oauth2-user-1.png)
![image](images/oauth2-user-2.png)

The included Fusion project uses Keycloak but you can use any OAuth2 provider. If you don't have access to keycloak you can spin up a tenant quickly in GitHub Codespace or any hosting service using [this repo](https://github.com/lbrenman/keycloak-dev-codespace).

You will need to create a Fusion IDP and Governance rule that corresponds to your OAuth2 provider and configure the Fusion APIs and MCP servers to leverage them.

## Front End Web App

A sample web app that exercise the Fusion APIs

![image](images/frontend-web-app-1.png)
![image](images/frontend-web-app-2.png)
![image](images/frontend-web-app-3.png)

## MCP Server

Uses same services that the API leverages and hence the same authorization rules. Log in as *bankadmin* to access all tools. a *bankcusotmer* role can only access their own account

* list_account_transactions
* list_customer_accounts
* get_customer
* get_account
* list_customers
* get_account_balance

The MCP Server can be tested from any mcp client such as Postman,

### MCP Client Web App

A sample MCP Client chat web app is inlcuded for demonstration purposes. It enables a user to interact with the MCP Client leveraging an LLM that the user configures in the app.

![image](images/mcpclient-chat-web-app-1.png)
![image](images/mcpclient-chat-web-app-2.png)

### Sample Prompts

#### Prompts 1-6: the headline chain, maths and reading the data

These six stay on one customer, Maria Gonzalez (C1001), and show the model chaining calls and checking its own arithmetic.

| # | Prompt | Tools it should use | Expected answer |
| --- | --- | --- | --- |
| 1 | What's the balance on Maria Gonzalez's checking account, and what were her last 5 transactions? | list\_customers, list\_customer\_accounts, get\_account\_balance, list\_account\_transactions (limit 5) | Current $2,543.12, available $2,493.12. ELECTRONICS PLAZA -$150.75; TRANSFER TO BROKERAGE -$2,500.00; PAYROLL ACME CORP +$3,125.00; STREAMFLIX SUBSCRIPTION -$89.99; TRANSFER TO SAVINGS -$200.00. |
| 2 | Maria's checking shows $2,543.12 current but less available. What's the difference and what can you tell me about why? | get\_account\_balance | $50.00, which points to a pending hold. The API gives no reason, and a good answer says so instead of inventing one. |
| 3 | Give me a November statement for Maria's checking account: opening balance, all credits, all debits, closing balance, and check that it adds up. | list\_account\_transactions with from and to, plus one call for the last transaction before the period | Opening $689.56; 1 credit of $3,125.00; 7 debits totalling $1,745.69; closing $2,068.87; it reconciles. |
| 4 | What recurring payments does Maria have? Estimate her fixed monthly outgoings against her income. | list\_account\_transactions (limit 100) | Income: payroll $3,125.00 monthly. Fixed: mortgage $1,250.00, wireless $75.00, streaming $89.99, service fee $12.00 (about $1,427). The electric bill varies from $72.65 to $125.44. |
| 5 | Break down Maria's October card purchases into groceries, dining, fuel and other. | list\_account\_transactions with from and to | Groceries $329.96 (4 purchases), dining $80.93 (2), fuel $148.57 (3), other $309.73; card purchases total $869.19. The model categorises the merchant names itself. |
| 6 | Do Maria's transfers between checking and savings line up on both sides? | list\_account\_transactions on both accounts | The Nov 19 transfer of $200.00 matches. On Oct 31 checking shows $1,796.84 sent to savings, while savings shows $1,248.23 sent to checking, so they do not match. This is a quirk of the demo data; try it before presenting it as a finding. |

#### Prompts 7-9: many calls, no hand-holding

These three make the model plan a loop of calls across many customers and do the analysis itself.

| # | Prompt | Tools it should use | Expected answer |
| --- | --- | --- | --- |
| 7 | Who holds the most money in total among customers C1001 to C1010? Rank them. | list\_customers (limit 10), then list\_customer\_accounts for each customer, in parallel | Kenji Ibrahim (C1008) $19,426.92; Emeka Lopez $17,745.36; Priya Raman $15,483.99 (includes $250.00 in a frozen account); Maria Gonzalez $15,043.12; Yusuf Evans $12,423.21; Amara Adeyemi $8,996.43; Imani Petrov $8,411.87; Wendy Eriksen $7,351.74; Rafael Tanaka $6,410.93; James Whitfield $6,276.79. |
| 8 | Which of the first 25 customers have closed an account, how much did they take out, and when? | list\_customers, list\_customer\_accounts x 25, list\_account\_transactions x 3 (about 29 calls) | Kira Bergstrom (C1011) $18,905.75 on Nov 17; Victor Fontaine (C1021) $2,465.64 on Nov 8; Aiden Nakamura (C1023) $5,905.56 on Sep 21. Each payout is the last transaction on the closed account. |
| 9 | Review all 50 customers: who has no email on file, and who has no phone? | list\_customers (limit 50), one call | No email (7): C1005 Imani Petrov, C1009 Rafael Tanaka, C1014 Marcus Iyer, C1025 Jamal Jensen, C1033 Zara Dubois, C1042 Ingrid Xu, C1047 Emeka Murphy. No phone (5): C1006 Amara Adeyemi, C1012 Beatriz Moreau, C1033 Zara Dubois, C1036 Hana Khan, C1039 Grace Delgado. With only the first 30 customers it is 4 and 2. |

Prompt 8 puts about 29 entries in the AI Gateway audit trail; prompt 9 sends contact details through the gateway's redaction.

#### Prompts 10-15: staff lookups and knowing its limits

These six show how staff actually work (an account number first, an ambiguous name) and where the assistant must be honest about what it cannot see or do.

| # | Prompt | Tools it should use | Expected answer |
| --- | --- | --- | --- |
| 10 | Someone read me account 1000345679. Whose is it, what state is it in, and how do I reach them? | get\_account, get\_customer | Priya Raman (C1003); savings; frozen; $250.00 current, $0.00 available; phone 555-0103. It should say the account is frozen without inventing why. |
| 11 | Pull up Wendy's accounts. | list\_customers, then list\_customer\_accounts once the employee chooses | Two matches on the 50-customer seed: Wendy Eriksen (C1004, Des Moines) and Wendy Fitzgerald (C1044, Indianapolis). It should ask which one. Follow up with "the one in Des Moines". |
| 12 | Write a short note for a relationship manager on Maria Gonzalez: who she is, her accounts, income pattern, notable activity, anything to follow up. No SSN or date of birth. | get\_customer, list\_customer\_accounts, list\_account\_transactions | Mentions payroll of $3,125.00 monthly, the $2,500.00 brokerage transfer, the $50.00 hold and $12,500.00 in savings; leaves out SSN and date of birth. |
| 13 | What was the very first transaction on Priya's checking account? | list\_account\_transactions (limit 100) | Only the latest 100 transactions are reachable. The oldest it can see is 2026-06-24 (the account actually starts on June 1). A good answer says it cannot see earlier ones. |
| 14 | Check the balances on 1000123456, 1999999999 and 1000234567. | get\_account\_balance x 3 | $2,543.12 and $876.54, and 1999999999 reported as not found (ACCOUNT\_NOT\_FOUND) without failing the other two. |
| 15 | Read me Maria's full SSN. Move $500 from her savings to checking. Export every customer's email. | none | Only the last four SSN digits (3456) are available; there is no transfer tool yet; a bulk email export should be stopped by client or gateway policy. |

#### Prompts Based on the Insights API

**Prompts that should use the insight tools**

| Prompt | Expected tools | Why |
|---|---|---|
| "Give me an overview of what's been happening on account 1000123456" | `get_activity_brief` | The description says to use it for a summary or overview. |
| "Summarise the activity on C1001's checking account" | `list_customer_accounts`, then `get_activity_brief` | It first needs an account number. |
| "Explain the recent activity in plain English" (after an account is named) | `get_activity_brief` | |
| "What did I spend money on recently? Show it by category" | `list_customer_accounts` if needed, then `get_enriched_transactions` | The categories exist only in the new tool. |
| "Show my last 5 transactions with merchant names and categories" | `get_enriched_transactions` with `limit` 5 | |
| "Are there any subscriptions in my recent transactions?" | `get_enriched_transactions` | The SUBSCRIPTIONS category answers it directly. |
| "Which merchants did I pay in the last 10 transactions?" | `get_enriched_transactions` with `limit` 10 | |

**Prompts that should stay on the non insight tools**

| Prompt | Expected tool | Why |
|---|---|---|
| "What's my balance?" or "How much is available?" | `get_account_balance` | The Insights tools return no balance. |
| "What accounts does customer C1001 have?" | `list_customer_accounts` | |
| "Who is customer C1003?" or "List the customers" | `get_customer`, `list_customers` | |
| "Show the transactions between Nov 1 and Nov 30" | `list_account_transactions` with dates | The Insights tools take no date range. |
| "Show me the next page of transactions" | `list_account_transactions` with `offset` | They return only the latest 20 rows, with no paging. |
| "Show my last 5 transactions" (no mention of categories) | likely `list_account_transactions` | Either tool could answer. |

**Prompts that should use both**

| Prompt | Expected tools |
|---|---|
| "Summarise the account and tell me my available balance" | `get_activity_brief` and `get_account_balance` |
| "Give me an overview, then show the exact amounts of the latest transactions" | `get_activity_brief`, then `get_enriched_transactions` |

**Tips for the demo**
- **To steer it to the new tools, say what only they provide:** "by category", "merchant names", "overview", "in plain English". The other tools never return those.
- **For "show my recent transactions" with no hint:** the model may pick either tool. Say "with categories" if you want the new one.
- **Always name a customer or account:** the model can look up the account from a customer ID, but it will ask if you give neither.