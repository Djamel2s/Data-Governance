# ShopFast — Data Quality Policy

**Version** 1.0 · **Owner** Chief Data Officer · **Approved by the Data Council on** 2 Dec 2026 · **Review** every 12 months

**1. Purpose.** In 2026 a unit change in payments made revenue appear 100x higher for a weekend. This policy makes sure that data used for decisions is measured, owned and protected against silent errors.

**2. Scope.** All tier-gold datasets (used by executives, finance or customers) — today: orders, payments, customers and their marts. Tier silver must follow sections 3 and 5 from Q2 2027.

**3. Principles.** (a) Every gold dataset has a named Owner and Steward. (b) Quality rules are written in plain words by the Steward, approved by the Owner, implemented as code by the Custodian. (c) Producers publish a data contract; breaking changes need consumer approval. (d) Bad data is quarantined, never silently deleted. (e) Quality is reported monthly.

**4. Standards.** Completeness: mandatory fields >= 99%. Uniqueness: primary keys 100%. Validity: codes follow ISO (country, currency, dates ISO 8601). Timeliness: gold data available by 06:00 Europe/Paris on business days.

**5. RACI.** Define threshold: Owner A, Steward R, Custodian C. Implement tests: Custodian A/R. Fix at source: Owner A, Steward R. Monthly report: Steward A/R, Data Council I. Approve exceptions: Data Council A.

**6. Incidents.** Critical (money, legal): stop the load, page the on-call Custodian, inform the Owner within 1 h. High: quarantine, Steward next business day. Medium/low: weekly / monthly review.

**7. Procedures.** GX suites in `quality/`, contracts in `contracts/`, runbooks in `runbooks/` (Git).

**8. Exceptions.** Granted by the Data Council for max. 3 months, recorded in the governance register.
