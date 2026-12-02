# ShopFast — Data Retention Policy (draft)

**Version:** 0.1 · **Owner:** ____________________ · **Approved by DPO on:** ____________________ · **Review:** every 12 months

## 1. Purpose and scope

Apply the storage-limitation principle (GDPR art. 5(1)(e)): keep personal data only as long as needed for its stated purpose or a documented legal obligation. This schedule covers the six categories below and their copies in the ShopFast systems identified by the inventory and lineage.

## 2. Retention schedule

| Data category | Example tables | Retention period | Starts from | Legal or business reason | Action at the end (delete / anonymise / archive) |
|---|---|---|---|---|---|
| Customer account | `raw.customers` | | | | |
| Orders & invoices | `raw.orders`, `raw.order_items`, `raw.payments` | 10 years for invoices | Invoice date | The exercise specifies 10-year retention for invoices. | Delete or anonymise when the retention period ends, subject to a documented legal hold. |
| Support tickets | `raw.support_tickets` | | | | |
| Marketing lists | `raw.marketing_campaign_export` | | | | |
| Analytics aggregates | Analytics marts | | | | |
| Logs & backups | `governance.erasure_log`; backups | | | | |

The provided exercise material specifies a 10-year period for invoices only. No retention period, start event, reason or end action is provided here for the other categories; leave those fields blank until confirmed by the course material or the data owner.

## 3. Legal hold

The data owner decides whether to suspend a deletion after the DPO's legal check. The custodian applies or releases the hold; the steward updates the inventory. Record the hold's scope, reason, decision-maker, start date and release date in a restricted governance record, without personal data in the general erasure log. The exercise material does not identify a specific legal-hold register or a review interval.

## 4. Roles (RACI)

**R** = performs the work · **A** = accountable · **C** = consulted · **I** = informed.

| Activity | Owner | DPO | Steward | Custodian |
|---|---:|---:|---:|---:|
| Define retention schedule | A | C | R | I |
| Approve retention schedule | A | C | I | I |
| Run purge | A | C | I | R |
| Check purge and update inventory | A | C | R | R |

These are the roles specified for the exercise: Owner decides, DPO performs the legal check, Custodian runs SQL, and Steward maintains the inventory.

## 5. Evidence

For erasure runs, log every action in `governance.erasure_log` without personal data. The exercise log records the timestamp, action, table name, affected-row count and a non-identifying note. Verify the result with queries and the Presidio scan as required by Exercise 4.
