# TASK 01

**Summary:** [9.x] Stand up a 9.x test cluster for the Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State reviews

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State
**Component / script:** Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State
**Blocked by:** None (start here)
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`

**Description:**

Every other task in this epic needs a 9.x cluster to test the three projects against, and an agreed target version. Elastic only supports upgrading to 9.x from the latest 8.x minor, so the path from our current 8.18/8.19 deployments has to be confirmed, and the test cluster should be **upgraded** (not created fresh on 9.x) so that the saved objects these projects rely on go through the same migrations as production.

**Acceptance Criteria:**

- Target 9.x minor version is chosen and recorded, with the reason
- Supported upgrade path from our current versions (8.18 → 8.19.x → 9.x) is documented with links to the Elastic upgrade guide
- A non-production cluster has been upgraded to the target 9.x version, and the Upgrade Assistant results from before the upgrade are saved
- Test data for the three projects is loaded before the upgrade: the Federal Overview dashboards (`federal_overview.ndjson`) for DHM; several spaces with a shared data view and deliberate duplicate data views for DDV; at least one space with `state:storeInSessionStorage=true` for KSS
- A credential with the same privileges as production is created for each of the three projects, and connection details are shared with the team (no secrets in the ticket)

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/2
