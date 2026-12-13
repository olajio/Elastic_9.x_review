# TASK 05

**Summary:** [9.x][DHM] Review Dashboard Health Monitor DOM selectors and panel-health detection against Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Dashboard Health Monitor
**Blocked by:** Task 01, Task 02
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `dashboard-health-monitor`

**Description:**

The collector in [kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor) reads the Kibana dashboard DOM to time each dashboard and classify every panel as `ok | empty | error | timeout | missing`. All selectors live in `src/dhm/selectors.py` (e.g. `[data-test-subj="embeddablePanel"]`, `controlGroup`, `embeddableError`, `embeddableStackTrace`, `emptyPlaceholder`, `lnsEmptyLayout`, `visNoResult`, `euiEmptyPrompt`, `dashboardPanelTitle`) and the classification in `src/dhm/render_detection.py`. Kibana 9.0 re-themed the UI and the dashboard/embeddable framework keeps changing between minors, so selector drift is the most likely way DHM breaks silently (e.g. every panel reported `missing` or `ok`).

**Acceptance Criteria:**

- `scripts/debug_spike.py` is run against several Federal Overview dashboards on 9.x and the raw panel DOM is saved as fixtures
- Each selector in `selectors.py` is confirmed present/absent on 9.x, and replacements are proposed for any that changed
- Each panel state (ok, empty, error, timeout, missing) is reproduced on 9.x — including Lens, TSVB/legacy, Vega, saved search and ES|QL panels if used — and DHM classifies it correctly
- Dashboard 'loaded' detection and per-panel render timing on 9.x are compared with 8.x for the same dashboards; a difference over 20% is explained
- Both backends (Playwright `collector.py` and Selenium `collector_selenium.py`) are run; the pinned `playwright==1.62.0` works with the installed Edge/Chrome against 9.x
- The unit tests (`tests/`) pass, and new 9.x DOM fixtures are proposed for them

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/6
