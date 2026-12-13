# TASK 07

**Summary:** [9.x][DHM] Review Dashboard Health Monitor Elasticsearch setup and writes (ILM, index template, data stream, bulk, API key) on 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Dashboard Health Monitor
**Blocked by:** Task 01, Task 02
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `dashboard-health-monitor`

**Description:**

`scripts/setup_elasticsearch.py` and `src/dhm/es_writer.py` in [kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor) create the `dashboard-health-monitor` ILM policy and index template (`es/ilm_policy.json`, `es/index_template.json`, data stream with `dynamic: false` and nested `panels`) and write results with `_bulk`. `scripts/check_access.py` uses `_security/_authenticate` and `_has_privileges`; `baseline.py` uses `_search`/`_count`. The collector API key (`es/api_key_collector_ccs.json`) includes `remote_indices` for CCS.

**Acceptance Criteria:**

- ILM policy and index template apply on 9.x without errors or deprecation warnings; any settings rejected or deprecated in 9.x are listed
- Data stream is created and a full collection cycle writes documents via `_bulk`; mapping (including nested `panels`) matches 8.x
- Confirm the data stream does not fall under logsdb/other 9.x default index modes unexpectedly, and document the effective index mode
- `check_access.py` passes on 9.x with the production-equivalent API key, including cross-cluster (CCS) reads with `remote_indices`
- `baseline.py` queries return the same results on 9.x for the same data
- Data written by 8.x and 9.x is readable side by side (no mapping conflicts during the upgrade window)

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/8
