# TASK 06

**Summary:** [9.x][DHM] Review Dashboard Health Monitor registry discovery, dashboard URLs and NDJSON import on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Dashboard Health Monitor
**Blocked by:** Task 01, Task 02
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `dashboard-health-monitor`

**Description:**

DHM builds its list of dashboards and panels either from the saved-objects export (`src/dhm/registry.py`, `federal_overview*.ndjson`) or live from the Saved Objects API (`src/dhm/discovery.py`, `GET /api/saved_objects/_find`). It then opens each dashboard at `/s/<space>/app/dashboards#/view/<id>?_g=...` (`collect_core.py`). In 9.x, dashboard saved objects are migrated to newer formats (panel JSON, references, sections) and dashboard URL/state handling can change.

**Acceptance Criteria:**

- The 8.x `federal_overview.ndjson` imports into 9.x without errors and all 22 dashboards / 215 data panels open
- A fresh 9.x export is taken; `scripts/build_registry.py` against it produces the same dashboard and panel set as the 8.x registry (differences listed)
- Live discovery via `_find` returns the same registry on 9.x, and any deprecation warning headers returned by the Saved Objects API are recorded
- Dashboard URLs built by `collect_core.py` (including the `_g` time range and space prefix) open the right dashboard with the right time range on 9.x
- Panel IDs/titles used to match DOM panels to registry panels are still available in 9.x (see the 8.19 note in `render_detection.py`)

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/7
