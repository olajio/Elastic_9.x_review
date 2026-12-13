# TASK 12

**Summary:** [9.x][KSS] Run Kibana Session State script, AAP playbook and test harness against Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Kibana Session State script
**Blocked by:** Task 11
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `kibana-session-state`

**Description:**

Validate the full run path of [reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session) on 9.x: the AAP playbook (`playbooks/reset_kibana_state_session.yml`) on the appserver, credential lookup from AWS Secrets Manager, curl/jq parsing of 9.x responses, the CSV report and `summarize_report.awk`. Also update the local mock (`tests/mock_kibana.py`) so the test suites reflect 9.x behaviour.

**Acceptance Criteria:**

- Script runs end to end against the 9.x test cluster (dry run and apply) across all spaces; the CSV report shows the correct before/after values
- Error handling still works on 9.x responses: auth failure, SSO/HTML pages, unknown setting, space not found (compare with `docs/test-plan.md` checks)
- The AAP job template runs the playbook against the 9.x cluster successfully
- `tests/mock_kibana.py` is updated (or a ticket is raised) so that `tests/run_tests.sh` and `tests/run_playbook_tests.sh` cover any 9.x response changes, and both suites pass
- The deployment rollout plan (`docs/jira-rollout-plan.md`) is updated with the order of work relative to the 9.x upgrade

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/13
