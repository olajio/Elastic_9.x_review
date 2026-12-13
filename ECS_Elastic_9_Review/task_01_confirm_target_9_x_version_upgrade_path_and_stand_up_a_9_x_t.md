# TASK 01

**Summary:** [9.x][Shared] Confirm target 9.x version, upgrade path and stand up a 9.x test cluster

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** None (start here)
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

Every other task in this epic needs a 9.x cluster to test against and an agreed target version. Elastic only supports upgrading to 9.x from the latest 8.x minor, so the path from our current 8.18/8.19 deployments has to be confirmed, and the test cluster should be upgraded the same way production will be (not created fresh on 9.x) so that saved-object migrations are exercised.

**What to check**

- Upgrade Assistant critical/warning deprecations on the current cluster
- Saved-object migrations completing cleanly on Kibana start after the upgrade

**Acceptance Criteria:**

- Target 9.x minor version is chosen and recorded, with the reason (e.g. latest patch of 9.x at review time)
- Supported upgrade path from our current versions (8.18 → 8.19.x → 9.x) is documented with links to the Elastic upgrade guide
- A non-production cluster (e.g. elktest) has been **upgraded** to the target 9.x version, and the Upgrade Assistant results from before the upgrade are saved
- Test data is loaded: the Federal Overview dashboards (`federal_overview.ndjson`), several spaces including a shared data view and deliberate duplicate data views, and at least one space with `state:storeInSessionStorage=true`
- API keys / users with the same privileges as production are created for each script, and connection details are shared with the team (no secrets in the ticket)

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/2
