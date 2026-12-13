# ECS Elastic 9 Review: Jira epic and tasks

Paste-ready Jira version of the Elastic 9.x review epic and its 13 tasks. The same issues are tracked on GitHub as [epic #1](https://github.com/olajio/Elastic_9.x_review/issues/1) with sub-issues #2 to #14.

## How to use

1. Create the epic from [`00_epic.md`](00_epic.md): copy the **Summary** into the summary field, set the other fields, and paste everything under **Description** into the description.
2. Create each task from its `task_NN_*.md` file the same way, and set **Epic Link** (or **Parent**, on team-managed projects) to the new epic. Paste the **Acceptance Criteria** into your acceptance-criteria field, or at the end of the description if your project has none.
3. After creating the issues, add "is blocked by" links using the **Blocked by** field of each task.

[`ALL_ISSUES.md`](ALL_ISSUES.md) holds the epic and every task in one file, if you prefer to work from a single document.

The text is Markdown without tables, which Jira Cloud's editor converts on paste. Priorities and story points are placeholders.

## Files

- [`00_epic.md`](00_epic.md): the epic
- **Task 01** (All three scripts): [9.x][Shared] Confirm target 9.x version, upgrade path and stand up a 9.x test cluster. Blocked by: None (start here). File: [`task_01_confirm_target_9_x_version_upgrade_path_and_stand_up_a_9_x_t.md`](task_01_confirm_target_9_x_version_upgrade_path_and_stand_up_a_9_x_t.md)
- **Task 02** (All three scripts): [9.x][Shared] Inventory the Elastic APIs, headers and privileges used by all three scripts and map them to 9.x breaking changes. Blocked by: Task 01. File: [`task_02_inventory_the_elastic_apis_headers_and_privileges_used_by_al.md`](task_02_inventory_the_elastic_apis_headers_and_privileges_used_by_al.md)
- **Task 03** (All three scripts): [9.x][Shared] Review authentication, API key privileges and Kibana internal-API restriction for our scripts. Blocked by: Task 01, Task 02. File: [`task_03_review_authentication_api_key_privileges_and_kibana_internal.md`](task_03_review_authentication_api_key_privileges_and_kibana_internal.md)
- **Task 04** (All three scripts): [9.x][Shared] Check TLS cipher and client compatibility (Python requests, curl, browsers) with Elastic 9.x. Blocked by: Task 01. File: [`task_04_check_tls_cipher_and_client_compatibility_python_requests_cu.md`](task_04_check_tls_cipher_and_client_compatibility_python_requests_cu.md)
- **Task 05** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor DOM selectors and panel-health detection against Kibana 9.x. Blocked by: Task 01, Task 02. File: [`task_05_review_dashboard_health_monitor_dom_selectors_and_panel_heal.md`](task_05_review_dashboard_health_monitor_dom_selectors_and_panel_heal.md)
- **Task 06** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor registry discovery, dashboard URLs and NDJSON import on Kibana 9.x. Blocked by: Task 01, Task 02. File: [`task_06_review_dashboard_health_monitor_registry_discovery_dashboard.md`](task_06_review_dashboard_health_monitor_registry_discovery_dashboard.md)
- **Task 07** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor Elasticsearch setup and writes (ILM, index template, data stream, bulk, API key) on 9.x. Blocked by: Task 01, Task 02. File: [`task_07_review_dashboard_health_monitor_elasticsearch_setup_and_writ.md`](task_07_review_dashboard_health_monitor_elasticsearch_setup_and_writ.md)
- **Task 08** (Dashboard Health Monitor): [9.x][DHM] Review Dashboard Health Monitor alerting rules and monitor dashboard (Vega) on Kibana 9.x. Blocked by: Task 01, Task 02. File: [`task_08_review_dashboard_health_monitor_alerting_rules_and_monitor_d.md`](task_08_review_dashboard_health_monitor_alerting_rules_and_monitor_d.md)
- **Task 09** (Duplicate Data View toolkit): [9.x][DDV] Review Duplicate Data View toolkit Data Views, Spaces and Saved Objects API calls on Kibana 9.x. Blocked by: Task 01, Task 02, Task 03. File: [`task_09_review_duplicate_data_view_toolkit_data_views_spaces_and_sav.md`](task_09_review_duplicate_data_view_toolkit_data_views_spaces_and_sav.md)
- **Task 10** (Duplicate Data View toolkit): [9.x][DDV] Validate Duplicate Data View toolkit detection, sharing rules and cleanup end to end on Kibana 9.x. Blocked by: Task 09. File: [`task_10_validate_duplicate_data_view_toolkit_detection_sharing_rules.md`](task_10_validate_duplicate_data_view_toolkit_detection_sharing_rules.md)
- **Task 11** (Kibana Session State script): [9.x][KSS] Review Kibana Session State script: advanced settings API and `state:storeInSessionStorage` on Kibana 9.x. Blocked by: Task 01, Task 02, Task 03. File: [`task_11_review_kibana_session_state_script_advanced_settings_api_and.md`](task_11_review_kibana_session_state_script_advanced_settings_api_and.md)
- **Task 12** (Kibana Session State script): [9.x][KSS] Run Kibana Session State script, AAP playbook and test harness against Kibana 9.x. Blocked by: Task 11. File: [`task_12_run_kibana_session_state_script_aap_playbook_and_test_harnes.md`](task_12_run_kibana_session_state_script_aap_playbook_and_test_harnes.md)
- **Task 13** (All three scripts): [9.x][Shared] Produce Elastic 9.x readiness report, remediation backlog and documentation updates for the three scripts. Blocked by: All other tasks (01 to 12). File: [`task_13_produce_elastic_9_x_readiness_report_remediation_backlog_and.md`](task_13_produce_elastic_9_x_readiness_report_remediation_backlog_and.md)

## Suggested order

1. Task 01 (test cluster), then Task 02 (API inventory).
2. In parallel: Tasks 03 and 04 (shared checks), Tasks 05 to 08 (Dashboard Health Monitor), Tasks 09 and 10 (Duplicate Data View toolkit), Tasks 11 and 12 (Kibana Session State script).
3. Task 13 (readiness report) last.
