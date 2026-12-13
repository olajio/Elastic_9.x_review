# TASK 03

**Summary:** [9.x][Shared] Review authentication, API key privileges and Kibana internal-API restriction for our scripts

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** Task 01, Task 02
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

All three scripts authenticate to Kibana with an API key (`Authorization: ApiKey …`) or basic auth / session cookie, and send `kbn-xsrf`. Kibana 9.0 blocks requests to routes marked `internal` unless they carry Kibana's internal-origin header, and Kibana privileges have been renamed and split over time. A call that quietly worked on 8.x may now return 400/403 even though the endpoint still exists.

**Acceptance Criteria:**

- For every Kibana route in the inventory, a live call on the 9.x test cluster with the production-equivalent credential confirms whether it is accepted, and the response code is recorded
- Any route rejected as internal is listed with the public replacement (or 'none'); we do not rely on sending the internal-origin header as a workaround without a documented decision
- The role descriptors / privileges for each script's API key (DHM `es/api_key_collector*.json` incl. `remote_indices` for CCS; DDV data view + saved objects read/write; KSS advanced settings write in every space) are re-validated on 9.x, and any renamed or deprecated Kibana feature privileges are listed
- Session-cookie auth used by DHM (`sid`) and basic auth used by KSS still work against 9.x, or the change is documented

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/4
