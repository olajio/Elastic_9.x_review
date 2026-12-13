# TASK 02

**Summary:** [9.x][DHM] Review Dashboard Health Monitor API calls, credentials and TLS connection on 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State
**Component / script:** Dashboard Health Monitor
**Blocked by:** Task 01
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `dashboard-health-monitor`

**Description:**

List every Kibana and Elasticsearch call the Dashboard Health Monitor ([kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor)) makes, and check each one, plus the credentials and TLS connection it uses, against Elastic 9.x. This is the checklist the other DHM tasks work from.

Known calls: `GET /api/saved_objects/_find` (discovery), `/s/<space>/app/dashboards#/view/<id>?_g=...` page loads, `PUT _ilm/policy/dashboard-health-monitor`, `PUT _index_template/dashboard-health-monitor`, `PUT/GET _data_stream/<name>`, `POST _bulk`, `_search`, `_count`, `GET _security/_authenticate`, `POST _security/user/_has_privileges`, `POST /api/alerting/rule`. Authentication: `Authorization: ApiKey …` with `kbn-xsrf`, or a Kibana `sid` session cookie; collector API key defined in `es/api_key_collector*.json` (with `remote_indices` for cross-cluster reads). Clients: Python `requests`, and Edge/Chrome via Playwright/Selenium.

**Acceptance Criteria:**

- A list of DHM's calls (endpoint, method, headers, privilege needed) is attached, each marked unchanged / deprecated / changed / removed / internal in 9.x with a link to the 9.x docs or release note
- Each Kibana call is made on the 9.x test cluster with the production-equivalent credential and accepted; any route rejected as internal has a public replacement identified
- The collector API key role descriptors are re-created on 9.x and `scripts/check_access.py` passes, including cross-cluster reads; any renamed or deprecated privileges are listed
- Both API-key and session-cookie authentication work for the browser collector on 9.x
- The DHM host completes a TLS handshake to the 9.x Elasticsearch and Kibana endpoints with certificate verification on, from Python and from the browser; OpenSSL/Python/browser versions are recorded

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/3
