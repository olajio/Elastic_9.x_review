# Elastic 9.x Review: Jira epic and tasks (all in one file)

Ready to paste into Jira. Each issue's fields are listed above its description. Priorities and story points are placeholders.

---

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

---

# TASK 01

**Summary:** [9.x][Shared] Confirm target 9.x version, upgrade path and stand up a 9.x test cluster

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** None (start here)
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

Every other task in this epic needs a 9.x cluster to test against and an agreed target version. Elastic only supports upgrading to 9.x from the latest 8.x minor, so the path from our current 8.18/8.19 deployments has to be confirmed, and the test cluster should be upgraded the same way production will be (not created fresh on 9.x) so that saved-object migrations are exercised.

**What to check**

- Upgrade Assistant critical/warning deprecations on the current cluster
- Saved-object migrations completing cleanly on Kibana start after the upgrade

**Acceptance Criteria:**

- Target 9.x minor version is chosen and recorded, with the reason (e.g. latest patch of 9.x at review time)
- Supported upgrade path from our current versions (8.18 → 8.19.x → 9.x) is documented with links to the Elastic upgrade guide
- A non-production cluster (e.g. elktest) has been **upgraded** to the target 9.x version, and the Upgrade Assistant results from before the upgrade are saved
- Test data is loaded: the Federal Overview dashboards (`federal_overview.ndjson`), several spaces including a shared data view and deliberate duplicate data views, and at least one space with `state:storeInSessionStorage=true`
- API keys / users with the same privileges as production are created for each script, and connection details are shared with the team (no secrets in the ticket)

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/2

---

# TASK 02

**Summary:** [9.x][Shared] Inventory the Elastic APIs, headers and privileges used by all three scripts and map them to 9.x breaking changes

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** Task 01
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

Build one matrix of every Elasticsearch/Kibana interaction the three scripts make, then check each one against the 9.0+ breaking changes, deprecations and release notes (Elasticsearch and Kibana, for every minor up to the target). This is the checklist the per-script tasks work from.

Known calls to start from:
- **DHM** ([kibana_dashboard_runtime_monitor](https://github.com/olajio/kibana_dashboard_runtime_monitor)): `GET /api/saved_objects/_find` (dashboard discovery), `/app/dashboards#/view/<id>?_g=...` page loads, `PUT _ilm/policy/dashboard-health-monitor`, `PUT _index_template/dashboard-health-monitor`, `PUT/GET _data_stream/<name>`, `POST _bulk`, `_search`, `_count`, `GET _security/_authenticate`, `POST _security/user/_has_privileges`, `POST /api/alerting/rule` (3 × `.es-query`).
- **DDV** ([duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit)): `GET /api/spaces/space`, `GET /s/<space>/api/data_views`, `GET/POST /s/<space>/api/data_views/default`, `GET /s/<space>/api/saved_objects/index-pattern/<id>`, `GET /s/<space>/api/saved_objects/_find`, `POST /s/<space>/api/saved_objects/_export`, `PUT /s/<space>/api/saved_objects/<type>/<id>`, `DELETE /s/<space>/api/data_views/data_view/<id>`.
- **KSS** ([reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session)): `GET /api/spaces/space`, `GET /s/<space>/api/kibana/settings`, `POST /s/<space>/api/kibana/settings/state:storeInSessionStorage`.

**Acceptance Criteria:**

- A matrix (markdown in this repo or a linked sheet) lists script → endpoint/method → headers used (`kbn-xsrf`, `Authorization: ApiKey`, cookie) → privilege needed → 9.x status
- Each endpoint is classified as public/documented or internal in 9.x, with a link to the 9.x API docs or release note used as evidence
- Each endpoint is marked unchanged / deprecated / changed / removed in 9.x, with the version where the change happened
- Anything marked deprecated, changed, removed or internal is linked to the per-script task that must test it

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/3

---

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

---

# TASK 04

**Summary:** [9.x][Shared] Check TLS cipher and client compatibility (Python requests, curl, browsers) with Elastic 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** Task 01
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

Elastic 9.x ships a newer JDK that drops TLS_RSA cipher suites, and TLS defaults can change. Our scripts connect from Python `requests`/`urllib3` (DHM, DDV), `curl` on the AAP appserver (KSS) and Edge/Chrome via Playwright/Selenium (DHM). Older OpenSSL builds or pinned cipher lists on the runners may fail the handshake after the upgrade.

**Acceptance Criteria:**

- Ciphers and TLS versions offered by the 9.x test cluster's Elasticsearch and Kibana endpoints are captured (e.g. `openssl s_client` / `nmap --script ssl-enum-ciphers`)
- Each runner (DHM host, DDV host, AAP appserver) completes a TLS handshake to the 9.x cluster with certificate verification on, and the OpenSSL/curl/Python versions are recorded
- Custom CA bundle handling (`--cacert`, `verify=`, `--no-verify-ssl`) still works on 9.x
- Any runner that needs an OS or package upgrade has a follow-up ticket

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/5

---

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

---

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

---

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

---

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

---

# TASK 09

**Summary:** [9.x][DDV] Review Duplicate Data View toolkit Data Views, Spaces and Saved Objects API calls on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Duplicate Data View toolkit
**Blocked by:** Task 01, Task 02, Task 03
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `duplicate-data-views`

**Description:**

`find_duplicate_dataviews.py`, `cleanup_duplicate_dataviews.py`, `shared_objects.py` and `dataview_rules.py` in [duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit) are written for Kibana 8.18. They list spaces, list data views per space, read each data view through the saved objects API (because `data_view/{id}` runs `field_caps`, which Kibana-only API keys are refused), find referencing objects with `_find`, export backups with `_export`, repoint references with saved-object updates and delete data views. The duplicate rule depends on the data view `name` attribute and on per-space reference counts.

**Acceptance Criteria:**

- Every call in the inventory for DDV is made on 9.x with the production-equivalent API key and returns the response shape the code expects (fields: `id`, `title`, `name`, `timeFieldName`, `namespaces`, `references`)
- `GET /s/<space>/api/saved_objects/index-pattern/<id>` still works with a Kibana-only API key on 9.x (or the replacement is identified)
- `_find` paging, `per_page` limits and `hasReference` filtering return the same reference counts on 9.x as on 8.x for the same data
- Any deprecation warnings returned by the Saved Objects API on 9.x are recorded, with a note on which calls need moving to a public replacement
- `python -m pytest tests` passes, and fixtures (e.g. `tests/fixtures/self_service_agency_dashboard.json`) are checked against a real 9.x export; differences are listed

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/10

---

# TASK 10

**Summary:** [9.x][DDV] Validate Duplicate Data View toolkit detection, sharing rules and cleanup end to end on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Duplicate Data View toolkit
**Blocked by:** Task 09
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `duplicate-data-views`

**Description:**

Run the whole toolkit in [duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit) against the 9.x test cluster and confirm it reaches the same decisions as on 8.x: KEEP, SAFE TO DELETE, REVIEW (SHARED), REVIEW (SHARED GROUP), REVIEW (PATTERN DIFFERS), and protection of `cdm-cdm*` IDs. Kibana 9.x changes to multi-space sharing, data view defaults and reference handling could change these results, which matters because cleanup deletes objects.

**Acceptance Criteria:**

- `--connectivity-check` succeeds on 9.x
- A dry run (`find_duplicate_dataviews.py --dry-run-delete --output csv`) on a 9.x space set seeded with known duplicates produces the same classification as on 8.x for the same objects; differences are explained
- Data views shared into several spaces are detected as shared on 9.x and are never marked safe to delete
- `cleanup_duplicate_dataviews.py --execute` on 9.x repoints references (dashboards, visualizations, Lens, saved searches) and deletes only the expected duplicates; affected dashboards still open without 'data view not found' errors
- NDJSON backups written on 9.x re-import cleanly into 9.x and restore the deleted data views
- Default data view handling (`/api/data_views/default`, `force`) behaves the same when the default is a deleted duplicate

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/11

---

# TASK 11

**Summary:** [9.x][KSS] Review Kibana Session State script: advanced settings API and `state:storeInSessionStorage` on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** Kibana Session State script
**Blocked by:** Task 01, Task 02, Task 03
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `kibana-session-state`

**Description:**

`reset_kibana_state_session.sh` in [reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session) lists all spaces (`GET /api/spaces/space`), reads `GET /s/<space>/api/kibana/settings`, and sets `POST /s/<space>/api/kibana/settings/state:storeInSessionStorage` to `false`. The `/api/kibana/settings` routes are not part of Kibana's documented public API, so they are the most exposed to Kibana 9.0's internal-API restriction. We also need to know whether the setting, its default and the underlying problem (“Unable to completely restore the URL”) still exist in 9.x — the upgrade may make the script unnecessary, or necessary again.

**Acceptance Criteria:**

- On 9.x with the production-equivalent credential, the settings GET and POST calls are tested in the default space and a non-default space; response codes and bodies are recorded
- If 9.x rejects the routes (e.g. as internal), a supported alternative is identified and documented (public API, saved-object update of the `config` object, or another method), with the trade-offs
- It is confirmed whether `state:storeInSessionStorage` still exists in 9.x, its default value, and whether user values set on 8.x survive the upgrade
- It is confirmed whether the 'Unable to completely restore the URL' error still reproduces on 9.x after an upgrade with the setting `true`
- A recommendation is recorded: keep the script as is, change it, or retire it after the upgrade

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/12

---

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

---

# TASK 13

**Summary:** [9.x][Shared] Produce Elastic 9.x readiness report, remediation backlog and documentation updates for the three scripts

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: impact on Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State script
**Component / script:** All three scripts
**Blocked by:** All other tasks (01 to 12)
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `cross-cutting`

**Description:**

Combine the findings of all tasks in this epic into one readiness report and turn every issue found into an actionable ticket.

**Acceptance Criteria:**

- Readiness report (markdown in this repo) gives a go/no-go per script — Dashboard Health Monitor, Duplicate Data View toolkit, Kibana Session State — with the evidence from each task
- Every breaking or behavioural change has a remediation ticket with owner, estimate and whether it must ship before, during or after the production upgrade
- A version-compatibility note is planned for each script's README (supported 8.x and 9.x versions, any version switches in the code), and stale '8.18'-only wording is ticketed for update
- A post-upgrade smoke-test checklist for the three scripts is written for use on the production upgrade day
- The report is reviewed with the team and the review outcome is recorded on the epic

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/14
