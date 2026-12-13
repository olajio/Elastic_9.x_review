# TASK 02

**Summary:** [9.x][Shared] Inventory the Elastic APIs, headers and privileges used by all three scripts and map them to 9.x breaking changes

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** Task 01
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

Build one matrix of every Elasticsearch/Kibana interaction the three scripts make, then check each one against the 9.0+ breaking changes, deprecations and release notes (Elasticsearch and Kibana, for every minor up to the target). This is the checklist the per-script tasks work from.

Known calls to start from:
- **DHM** ([kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor)): `GET /api/saved_objects/_find` (dashboard discovery), `/app/dashboards#/view/<id>?_g=...` page loads, `PUT _ilm/policy/dashboard-health-monitor`, `PUT _index_template/dashboard-health-monitor`, `PUT/GET _data_stream/<name>`, `POST _bulk`, `_search`, `_count`, `GET _security/_authenticate`, `POST _security/user/_has_privileges`, `POST /api/alerting/rule` (3 × `.es-query`).
- **DDV** ([duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit)): `GET /api/spaces/space`, `GET /s/<space>/api/data_views`, `GET/POST /s/<space>/api/data_views/default`, `GET /s/<space>/api/saved_objects/index-pattern/<id>`, `GET /s/<space>/api/saved_objects/_find`, `POST /s/<space>/api/saved_objects/_export`, `PUT /s/<space>/api/saved_objects/<type>/<id>`, `DELETE /s/<space>/api/data_views/data_view/<id>`.
- **KSS** ([reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session)): `GET /api/spaces/space`, `GET /s/<space>/api/kibana/settings`, `POST /s/<space>/api/kibana/settings/state:storeInSessionStorage`.

**Acceptance Criteria:**

- A matrix (markdown in this repo or a linked sheet) lists script → endpoint/method → headers used (`kbn-xsrf`, `Authorization: ApiKey`, cookie) → privilege needed → 9.x status
- Each endpoint is classified as public/documented or internal in 9.x, with a link to the 9.x API docs or release note used as evidence
- Each endpoint is marked unchanged / deprecated / changed / removed in 9.x, with the version where the change happened
- Anything marked deprecated, changed, removed or internal is linked to the per-script task that must test it

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/3
