# EPIC

**Summary:** Elastic 9.x review: Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State

**Issue Type:** Epic
**Epic Name:** Elastic 9.x Script Review
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `upgrade-review`, `kibana`

**Description:**

We plan to move from Elastic 8.18/8.19 to Elastic 9.x. This epic reviews whether the upgrade affects **three projects only**, and what has to change in each before we upgrade:

| Project | Repository | How it uses the stack |
| --- | --- | --- |
| **Dashboard Health Monitor (DHM)** | [kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor) | Drives Edge/Chrome with Playwright (Selenium fallback), reads the Kibana DOM to time dashboards and classify panels, builds its registry from the Saved Objects API / an NDJSON export, writes results to a `dashboard-health-monitor` data stream, alerts through three `.es-query` Kibana rules and shows results on a Vega-based monitor dashboard. |
| **Duplicate Data View toolkit (DDV)** | [duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit) | Uses the Spaces, Data Views and Saved Objects APIs (`_find`, `_export`, get/update/delete) to find duplicate data views per space, repoint references and delete the duplicates, with NDJSON backups. Currently written for Kibana 8.18. |
| **Kibana Session State script (KSS)** | [reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session) | Bash/curl/jq script, run from AAP, that lists every space and resets the advanced setting `state:storeInSessionStorage` via `/api/kibana/settings` on 100+ deployments. |

Elastic 9.x changes that can affect these projects include: Kibana restricting external access to **internal** HTTP APIs, removed legacy endpoints, changes to Kibana privileges, the re-themed Kibana UI (DOM/CSS changes), saved-object migrations, the bundled JDK dropping TLS_RSA cipher suites, and the requirement to be on the latest 8.x before upgrading to 9.x. Each project's tasks check its own API calls, credentials, TLS connection and behaviour against these changes on a 9.x test cluster.

**In scope:** the three projects above: their code, config, tests, Ansible/AAP wrappers and the Kibana objects they create.
**Out of scope:** any other script, dashboard or data stream; the production upgrade itself; code fixes beyond small spikes (fixes are ticketed separately from the findings).

**Definition of done**

- A 9.x test cluster is available with test data for the three projects
- For each project, every Kibana/Elasticsearch API, header, privilege and (for DHM) UI selector it uses is listed and classified for 9.x (unchanged / deprecated / changed / removed / internal)
- Each project has been run end to end against 9.x, with results recorded in its tasks
- Every breaking or behavioural change found has a follow-up remediation ticket with an owner and estimate
- A readiness report gives a go/no-go for each of the three projects and is reviewed with the team

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/1
