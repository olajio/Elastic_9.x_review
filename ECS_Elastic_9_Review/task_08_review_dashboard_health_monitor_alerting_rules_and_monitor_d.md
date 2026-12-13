# TASK 08

**Summary:** [9.x][DHM] Review Dashboard Health Monitor alerting rules and monitor dashboard (Vega) on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Dashboard Health Monitor
**Blocked by:** Task 01, Task 02
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `dashboard-health-monitor`

**Description:**

DHM alerts through three Kibana rules (`es/alerting/dead_mans_switch_rule.json`, `load_time_rule.json`, `panel_health_rule.json`; rule type `.es-query`, consumer `stackAlerts`) and shows results on a monitor dashboard built by `scripts/build_monitor_dashboard.py` / `scripts/monitor_vega.py` (Vega v5 / Vega-Lite v5 specs). Kibana 9.0 removed legacy alerting endpoints and continues to change rule schemas, connectors and Vega/visualization support.

**Acceptance Criteria:**

- All three rule payloads are created on 9.x through the public alerting API without schema errors; any changed fields (params, actions, frequency, consumer) are listed
- Each rule fires on 9.x when its condition is forced (slow dashboard, failing panel, no data / dead man's switch) and the configured action/connector delivers
- Rules created on 8.x survive the upgrade and keep running (check rule execution status after the upgrade)
- The monitor dashboard is built on 9.x and every Vega panel renders without errors; the Vega/Vega-Lite version bundled with 9.x is recorded
- Links from the monitor dashboard to the monitored dashboards work on 9.x

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/9
