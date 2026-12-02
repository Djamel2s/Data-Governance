# Erasure runbook — request DSAR-2026-014 (Camille Rousseau)

**Deadline:** 1 January 2027 (one month from receipt on 1 December 2026)
**Owner of the decision:** ShopFast customer-data owner (name not provided) · **DPO:** Student acting in the DPO role for this exercise · **Executed by (custodian):** shopfast_admin (local training database)
**Inventory steward:** Karim Benali (Analytics Engineer)

## 1. Identify the person (all accounts!)

| System / table | How we searched                          | IDs found    |
| -------------- | ---------------------------------------- | ------------ |
| raw.customers  | Searched by customer ID, email, and name | 10423; 11233 |

## 2. Inventory of her data (use lineage from CTP 3 + your inventory from the CM 2 lab)

| Where                                   | What | Action: DELETE / ANONYMISE / KEEP | Legal reason if kept | Rows |
| --------------------------------------- | ---- | --------------------------------- | -------------------- | ---- |
| raw.customers                           | Customer profiles for accounts 10423 and 11233 | DELETE | | 2 |
| raw.orders                              | Order records; remove the customer link and retain only invoice-required transaction facts | ANONYMISE | Retain only invoice-related records for 10 years from the invoice date as specified in the exercise; restrict access to Finance. | 9 |
| raw.order_items                         | Invoice line details linked through retained order records | KEEP | Retain only where needed as invoice detail, for 10 years from the invoice date; restrict access to Finance. | 15 |
| raw.payments                            | Payment evidence; remove card_last4 and retain required transaction facts | ANONYMISE | Retain only payment evidence needed for invoices for 10 years from the invoice date; restrict access to Finance. | 9 |
| raw.support_tickets                     | Tickets 30421 and 30422, including messages and agent notes | DELETE | | 2 |
| raw.marketing_campaign_export           | Matching campaign record; remove from active marketing and stop promotional emails | DELETE | | 1 |
| analytics.* / dbt DuckDB file           | Delete customer profiles and linked analytics facts; rebuild derived models after source cleanup | DELETE | No separate retention need for derived analytics; retain required invoice records only in the restricted finance record. | See counts |
| CSV files and exports                   | Removed matching rows from local CSV copies; refreshed redacted-ticket and findings outputs | DELETE | These working copies are not the designated invoice record. | 48 |
| readme                                  | Account-specific masked-view note remains unchanged; anonymisation is pending | ANONYMISE (pending) | Keep only the general learning point; no operational need for the account-specific example. | 1 |
| erasure_request_10423.txt                | Original training request remains unchanged; anonymisation is pending | ANONYMISE (pending) | Retain only the request date and scope as restricted accountability evidence; schedule not provided. | 1 |
| OpenRefine projects and recipes          | Recipe files were found; no project found in the datagov folder. User workspace not checked. | KEEP pending check | Do not claim deletion until the workspace is checked; remove any matching project/export if found. | Unknown |
| Backups and existing logs                | Not checked; custodian to verify backup expiry, restore controls and existing log contents | KEEP pending check | Retain only if legally necessary, restrict access, and purge at the approved expiry; no schedule or backup evidence was provided. | Unknown |

## 3. Execution (SQL file name, date, who)

`erase_10423.sql` was executed on 1 December 2026 in the local `shopfast` training database by `shopfast_admin`, in one transaction. It created `governance.erasure_log` and recorded 8 actions using only timestamps, table names, counts and fixed non-identifying notes; the log contains no customer identifiers or contact details.

## 4. Verification (queries proving nothing is left, Presidio re-scan)

Post-commit checks returned 0 matching rows in `raw.customers`, `raw.support_tickets`, `raw.marketing_campaign_export`, `analytics.customers` and `analytics.orders`. The 9 source orders were unlinked from the accounts, 9 payment rows had `card_last4` cleared, and 15 invoice line items were retained. All 8 audit entries persisted.

The local CSV cleanup removed 48 matching rows across source and generated CSVs. DuckDB verification returned 0 target rows in `stg_customers`, `stg_orders`, `dim_customers` and `fct_orders`, and 0 related item/payment copies for the affected orders. Presidio was rerun on 420 remaining tickets; the refreshed output has 466 findings and neither requested ticket appears in the findings or redacted-ticket file.

Not complete across all locations: the original request file and account-specific `readme` note remain unchanged; the user's OpenRefine workspace, backups, existing logs and external email service have not been checked. Do not represent the request as fully erased until these are resolved.

## 5. Answer to the customer (draft; 5 lines)

Dear Camille,  
We deleted your account profiles, support tickets and marketing-export record from the local systems and data copies we reviewed, and removed your profile and order rows from analytics.  
We unlinked nine order records from your accounts and removed card-last-four values; invoice-related order, line-item and payment records are retained for 10 years from each invoice date, with restricted Finance access.  
We re-ran the support-ticket privacy scan and confirmed the two requested tickets are absent from the refreshed outputs.  
Checks of the original request/README, OpenRefine workspace, backups/logs and external email service remain outstanding, so we will send final confirmation after completing them.
