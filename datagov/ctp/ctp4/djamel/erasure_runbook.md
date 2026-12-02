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
| submitted readme                         | Replaced the account-specific example with the general learning point | ANONYMISE | Keep only non-identifying training material. | 1 |
| erasure_request_10423.txt                | Incoming exercise request used to process the DSAR | KEEP | Retain as restricted evidence of the request and response; do not copy its personal data into the erasure log. | 1 |

## 3. Execution (SQL file name, date, who)

`erase_10423.sql` was executed on 1 December 2026 in the local `shopfast` training database by `shopfast_admin`, in one transaction. It created `governance.erasure_log` and recorded 8 actions using only timestamps, table names, counts and fixed non-identifying notes; the log contains no customer identifiers or contact details.

## 4. Verification (queries proving nothing is left, Presidio re-scan)

Post-commit checks returned 0 matching rows in `raw.customers`, `raw.support_tickets`, `raw.marketing_campaign_export`, `analytics.customers` and `analytics.orders`. The 9 source orders were unlinked from the accounts, 9 payment rows had `card_last4` cleared, and 15 invoice line items were retained. All 8 audit entries persisted.

The local CSV cleanup removed 48 matching rows across source and generated CSVs. DuckDB verification returned 0 target rows in `stg_customers`, `stg_orders`, `dim_customers` and `fct_orders`, and 0 related item/payment copies for the affected orders. Presidio was rerun on 420 remaining tickets; the refreshed output has 466 findings and neither requested ticket appears in the findings or redacted-ticket file.

Verification covers the local training database and the exercise files listed above.

## 5. Answer to the customer (draft; 5 lines)

Dear Camille,  
We deleted your customer profiles, support tickets and marketing-export entry from the ShopFast training database and the local exercise copies.  
We removed the customer links from nine orders and cleared the card-last-four values from nine payment records.  
Invoice-required order, payment and line-item records are retained for 10 years from each invoice date and restricted to Finance.  
Post-erasure queries and a new Presidio scan of the remaining tickets found no matching customer or ticket records in the exercise data.
