# ShopFast — Data Retention Policy

**Version:** 1.0 · **Owner:** Head of Sales · **DPO review:** 2 December 2026 · **Review:** annually

## 1. Purpose and scope

Apply the GDPR storage-limitation principle (art. 5(1)(e)): keep personal data only while needed for its stated purpose or a legal obligation. This schedule covers ShopFast source tables, support and marketing exports, analytics datasets, logs and backups, including copies and derived datasets.

## 2. Retention schedule

| Data category | Example tables | Retention period | Starts from | Legal or business reason | Action at the end |
|---|---|---|---|---|---|
| Customer account | `raw.customers` | While the account is active. Delete inactive online accounts after 2 years without activity. | Last account activity | Account and contract administration; CNIL considers 2 years proportionate for inactive online accounts. | Delete the inactive account. Keep only records required for a separate legal obligation or claim in restricted archive. |
| Orders & invoices | `raw.orders`, `raw.order_items`, `raw.payments` | 10 years for invoice records. | Invoice date | The CTP4 exercise specifies 10 years for invoices; French accounting records are subject to a 10-year retention requirement. | At expiry, delete or anonymise records unless a legal hold applies. |
| Support tickets | `raw.support_tickets` | Keep while the case is being handled. After closure, retain only evidence needed for a claim, until the applicable limitation period expires (5 years where Civil Code art. 2224 applies). | Ticket closure; for a claim, the date the facts giving rise to the claim were known or should have been known. | Resolve customer queries and complaints; preserve only necessary evidence for a legal claim. | Delete ticket content and attachments when the support purpose and any applicable claim period end. |
| Marketing lists | `raw.marketing_campaign_export` | During the customer relationship, then up to 3 years after it ends. Stop using the data immediately after consent withdrawal or objection. | End of the commercial relationship (for example, last purchase or last customer contact). | CNIL guidance for customer prospecting data. | Remove from active campaign lists at withdrawal or objection; delete remaining prospecting data at the end of the retention period. |
| Analytics aggregates | Analytics marts | Identifiable or pseudonymised data: while the approved analysis purpose remains. Irreversibly anonymised aggregates: while useful for reporting. | Data collection or the end of the analysis purpose. | Pseudonymised data remains personal data; genuinely anonymous data is no longer subject to GDPR retention limits. | Delete or irreversibly anonymise personal data when the purpose ends. Delete anonymous aggregates when no longer useful. |
| Logs & backups | `governance.erasure_log`; operational/security logs; database backups | Security logs: 6 months to 1 year. Backups: one scheduled rotation cycle. | Log event or backup creation. | Security traceability and service recovery. CNIL recommends a rolling 6-to-12-month period for logs in ordinary cases. | Delete logs at expiry and overwrite backups at rotation. Apply pending erasures before a restored backup is returned to use. |

## 3. Legal hold

The Owner may suspend deletion after the DPO's legal review, and only for the records relevant to the matter. The Custodian pauses the purge; the Steward records the scope, reason, decision-maker, start date and release date in a restricted governance record. Do not put personal data in the general erasure log. When the hold is released, resume the original retention period and delete records whose period has expired.

## 4. Roles (RACI)

**R** = performs the work · **A** = accountable · **C** = consulted · **I** = informed.

| Activity | Owner | DPO | Steward | Custodian |
|---|---:|---:|---:|---:|
| Define retention periods and purposes | A | C | R | I |
| Approve the schedule | A | C | I | I |
| Run the purge | A | C | I | R |
| Check the purge and update the inventory | A | C | R | R |

The roles follow the CTP4 exercise: Owner decides, DPO performs the legal check, Custodian runs SQL, and Steward maintains the inventory.

## 5. Evidence

For each purge, record the timestamp, action, table, row count and a non-identifying note in `governance.erasure_log`. Verify the result with post-purge queries and the Presidio scan. Do not include names, email addresses, customer IDs or ticket text in the erasure log.

## References

- [CNIL — Durées de conservation des données](https://www.cnil.fr/fr/passer-laction/les-durees-de-conservation-des-donnees)
- [CNIL — Référentiel de gestion des activités commerciales](https://www.cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf)
- [CNIL — Tracer les opérations](https://www.cnil.fr/fr/securite-tracer-les-operations)
- [Code civil, article 2224](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000019017112)
