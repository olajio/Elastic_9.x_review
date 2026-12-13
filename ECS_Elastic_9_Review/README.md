# ECS Elastic 9 Review: Jira epic and tasks

Paste-ready Jira version of the Elastic 9.x review epic and its 11 tasks. The epic covers three projects only: **Dashboard Health Monitor**, **Duplicate Data View toolkit** and **Kibana Session State**. The same issues are tracked on GitHub as [epic #1](https://github.com/olajio/Elastic_9.x_review/issues/1) and its sub-issues.

## How to use

1. Create the epic from [`00_epic.md`](00_epic.md): copy the **Summary** into the summary field, set the other fields, and paste everything under **Description** into the description.
2. Create each task from its `task_NN_*.md` file the same way, and set **Epic Link** (or **Parent**, on team-managed projects) to the new epic. Paste the **Acceptance Criteria** into your acceptance-criteria field, or at the end of the description if your project has none.
3. After creating the issues, add "is blocked by" links using the **Blocked by** field of each task.

[`ALL_ISSUES.md`](ALL_ISSUES.md) holds the epic and every task in one file, if you prefer to work from a single document.

The text is Markdown without tables, which Jira Cloud's editor converts on paste. Priorities and story points are placeholders.

## Files

- [`00_epic.md`](00_epic.md): the epic
- **Task 01** (Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State): [9.x] Stand up a 9.x test cluster for the Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State reviews. Blocked by: None (start here). File: [`task_01_stand_up_a_9_x_test_cluster_for_the_dashboard_health_monitor.md`](task_01_stand_up_a_9_x_test_cluster_for_the_dashboard_health_monitor.md)
- **Task 02** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor API calls, credentials and TLS connection on 9.x. Blocked by: Task 01. File: [`task_02_review_dashboard_health_monitor_api_calls_credentials_and_tl.md`](task_02_review_dashboard_health_monitor_api_calls_credentials_and_tl.md)
- **Task 03** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor DOM selectors and panel-health detection against Kibana 9.x. Blocked by: Task 01, Task 02. File: [`task_03_review_dashboard_health_monitor_dom_selectors_and_panel_heal.md`](task_03_review_dashboard_health_monitor_dom_selectors_and_panel_heal.md)
- **Task 04** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor registry discovery, dashboard URLs and NDJSON import on Kibana 9.x. Blocked by: Task 01, Task 02. File: [`task_04_review_dashboard_health_monitor_registry_discovery_dashboard.md`](task_04_review_dashboard_health_monitor_registry_discovery_dashboard.md)
- **Task 05** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor Elasticsearch setup and writes (ILM, index template, data stream, bulk, API key) on 9.x. Blocked by: Task 01, Task 02. File: [`task_05_review_dashboard_health_monitor_elasticsearch_setup_and_writ.md`](task_05_review_dashboard_health_monitor_elasticsearch_setup_and_writ.md)
- **Task 06** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor alerting rules and monitor dashboard (Vega) on Kibana 9.x. Blocked by: Task 01, Task 02. File: [`task_06_review_dashboard_health_monitor_alerting_rules_and_monitor_d.md`](task_06_review_dashboard_health_monitor_alerting_rules_and_monitor_d.md)
- **Task 07** (Duplicate Data View toolkit): [9.x][DDV] Review Duplicate Data View toolkit API calls, credentials and TLS connection on Kibana 9.x. Blocked by: Task 01. File: [`task_07_review_duplicate_data_view_toolkit_api_calls_credentials_and.md`](task_07_review_duplicate_data_view_toolkit_api_calls_credentials_and.md)
- **Task 08** (Duplicate Data View toolkit): [9.x][DDV] Validate Duplicate Data View toolkit detection, sharing rules and cleanup end to end on Kibana 9.x. Blocked by: Task 07. File: [`task_08_validate_duplicate_data_view_toolkit_detection_sharing_rules.md`](task_08_validate_duplicate_data_view_toolkit_detection_sharing_rules.md)
- **Task 09** (Kibana Session State script): [9.x][KSS] Review Kibana Session State script: settings API, credentials and TLS connection on Kibana 9.x. Blocked by: Task 01. File: [`task_09_review_kibana_session_state_script_settings_api_credentials.md`](task_09_review_kibana_session_state_script_settings_api_credentials.md)
- **Task 10** (Kibana Session State script): [9.x][KSS] Run Kibana Session State script, AAP playbook and test harness against Kibana 9.x. Blocked by: Task 09. File: [`task_10_run_kibana_session_state_script_aap_playbook_and_test_harnes.md`](task_10_run_kibana_session_state_script_aap_playbook_and_test_harnes.md)
- **Task 11** (Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State): [9.x] Produce Elastic 9.x readiness report and remediation backlog for Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State. Blocked by: All other tasks (01 to 10). File: [`task_11_produce_elastic_9_x_readiness_report_and_remediation_backlog.md`](task_11_produce_elastic_9_x_readiness_report_and_remediation_backlog.md)

## Suggested order

1. Task 01: 9.x test cluster with test data for the three projects.
2. In parallel, one stream per project:
   - Dashboard Health Monitor: Task 02 first, then Tasks 03 to 06.
   - Duplicate Data View toolkit: Task 07, then Task 08.
   - Kibana Session State: Task 09, then Task 10.
3. Task 11: readiness report, last.
