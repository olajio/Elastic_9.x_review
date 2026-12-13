# EPIC

**Summary:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script

**Issue Type:** Epic
**Epic Name:** Elastic 9.x Script Review
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `upgrade-review`, `kibana`

**Description:**

We plan to move from Elastic 8.18/8.19 to Elastic 9.x. Three scripts we built talk directly to Kibana and Elasticsearch, and any of them can break or change behaviour after the upgrade:

- **Dashboard Health Monitor (DHM)** ([kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor)): Drives Edge/Chrome with Playwright (Selenium fallback), reads the Kibana DOM to time dashboards and classify panels, builds its registry from the Saved Objects API / an NDJSON export, writes results to a `dashboard-health-monitor` data stream, alerts through three `.es-query` Kibana rules and shows results on a Vega-based monitor dashboard.
- **Duplicate Data View toolkit (DDV)** ([duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit)): Uses the Spaces, Data Views and Saved Objects APIs (`_find`, `_export`, get/update/delete) to find duplicate data views per space, repoint references and delete the duplicates, with NDJSON backups. Currently written for Kibana 8.18.
- **Kibana Session State script (KSS)** ([reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session)): Bash/curl/jq script, run from AAP, that lists every space and resets the advanced setting `state:storeInSessionStorage` via `/api/kibana/settings` on 100+ deployments.

Elastic 9.0 introduced changes with real impact on automation like this: Kibana restricts external access to **internal** HTTP APIs, legacy endpoints were removed, the UI was re-themed (DOM/CSS changes), `logs-*` data streams default to logsdb, the bundled JDK drops TLS_RSA cipher suites, and 9.x upgrades require being on the latest 8.x first. This epic reviews each script against those changes, tests it on a 9.x cluster, and ends with a readiness report and a remediation backlog.

**In scope:** reviewing and testing the three scripts (code, config, tests, Ansible/AAP wrappers, Kibana saved objects they create) against Elastic 9.x.
**Out of scope:** the production upgrade itself; code fixes beyond small spikes (fixes are ticketed separately from the findings of this epic).

**Definition of done**

- Target 9.x version is agreed and a non-production 9.x cluster is available with representative test data
- Every Kibana/Elasticsearch API, header, privilege and UI selector used by the three scripts is listed and classified (unchanged / deprecated / changed / removed / internal) for 9.x
- Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script have each been run end to end against 9.x, with results recorded in their task
- Every breaking or behavioural change found has a follow-up remediation ticket with an owner and estimate
- A readiness report gives a go/no-go per script and the order of work relative to the upgrade, and is reviewed with the team

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/1
