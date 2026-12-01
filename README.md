## Epic

**Summary:** Assess Elastic 9.x upgrade impact on Dashboard Health Monitor (Project 13) and ELK automation/scripts

**Description:**
As part of the planned move from Elastic 8.19.x to Elastic 9.x, review the stack-wide changes in 9.x and determine their impact on the CCS Dashboard Health Monitor (Project 13) and on the other scripts, pipelines, and dashboards that depend on Elasticsearch/Kibana APIs. Elastic 9.0 introduced several changes with real automation impact: a permanent switch from the Java SecurityManager to Entitlements, restricted access to Kibana's internal HTTP APIs, removed legacy alerting endpoints, logsdb becoming the default index mode for `logs-*` data streams, dropped TLS_RSA cipher support (JDK 24), and various ES|QL/Dashboards API schema changes carried through 9.1/9.2. The upgrade path itself requires being on 8.19.x first — there is no direct path from 8.17 or earlier.

This epic covers auditing current automation against those changes, validating on the elktest cluster, and producing a go/no-go readiness assessment before touching production.

**Acceptance Criteria:**
- All Elastic-dependent scripts (`ccs_health_check.py`, `es_csv_export.py`, `es_apikey_inventory.py`, `es_role_auto_update.py`) have been checked against 9.x API/behavior changes and any required code changes are identified and ticketed
- Dashboard Health Monitor (Project 13) alerting path (Kibana Stack Rules / Elasticsearch Query rule type) is confirmed functional on Elastic 9.x in elktest
- Impact of the Kibana internal-API access restriction (9.0.0) on any internal-API calls used by monitoring/automation is documented
- Impact of logsdb becoming the default index mode on `logs-onemain-ciam-prod` and `logs-mainframe-prod` (ignored-fields handling, PII scrub pipeline) is documented
- Impact of the SecurityManager→Entitlements change and TLS_RSA cipher drop on current TLS/cert setup (Venafi cert consolidation) is documented
- A written readiness report is produced summarizing findings, required remediations, and a recommended upgrade order (8.19.x → 9.x), reviewed with Gurpreet Bedi

## Tasks

**1. Inventory current Elastic API/version dependencies in scripts and dashboards**
Catalog every Elasticsearch/Kibana API call (REST endpoints, internal APIs, Dashboards API) used by `ccs_health_check.py`, the other `es_*` tools, and the Dashboard Health Monitor's Kibana Stack Rules, noting whether each is a documented public API.
- AC: Inventory spreadsheet/doc listing each script, the APIs it calls, and whether each is public or internal.

**2. Validate Dashboard Health Monitor (Project 13) against Kibana's internal-API restriction**
Since Kibana 9.0 blocks external access to internal APIs, confirm `.ccs-health-monitor` writes, `GET /_remote/info` calls, and the CCS smoke tests use only supported/public endpoints; fix any that don't.
- AC: Confirmed (with evidence) that Project 13's data path uses no internal Kibana APIs, or remediation plan filed if it does.

**3. Review alerting/Watcher migration compatibility with Elastic 9.x**
Elastic 9.0 removed legacy alerting endpoints. Confirm the Kibana Alert Rules (Elasticsearch Query rule type) used for CCS health alerting, and the in-progress Watcher→Alert Rules migration, are unaffected or identify needed rule-definition changes.
- AC: Alert rule definitions tested on elktest running 9.x; any breakage documented with fix.

**4. Assess logsdb default index mode impact on PII scrub and ignored-fields work**
Elastic 9.0 defaults new/upgraded `logs-*` data streams to logsdb index mode. Evaluate effect on `logs-onemain-ciam-prod` (fields-to-`_ignored` issue) and the `logs-mainframe-prod` PII scrub pipeline.
- AC: Written assessment of logsdb mode effects on mapping, ingest pipelines, and the two affected data streams, with any mitigation steps.

**5. Review security/TLS changes (Entitlements, TLS_RSA cipher drop) against current setup**
Elastic 9.x permanently replaces the Java SecurityManager with Entitlements and drops TLS_RSA cipher support (JDK 24). Check for impact on any custom plugins and on the Venafi certificate consolidation (SRE1-2752/CHG0136508).
- AC: Confirmed no custom plugin relies on SecurityManager behavior; cipher suite compatibility confirmed for current certs/clients.

**6. Stand up Elastic 9.x on elktest and run end-to-end validation**
Upgrade the elktest cluster (already on 8.19.x post-RHEL9 migration) to 9.x and run the Dashboard Health Monitor, synthetics monitors, and core dashboards against it.
- AC: elktest running Elastic 9.x; Dashboard Health Monitor, Synthetics, and key dashboards verified working with no errors.

**7. Produce 9.x upgrade readiness report and recommended plan**
Consolidate findings from tasks 1–6 into a readiness report: what breaks, what needs code/config changes, and a recommended sequencing for the prod 9.x upgrade (tying into the existing 8.19.x/RHEL9 migration timeline).
- AC: Report reviewed with Gurpreet Bedi; go/no-go and remediation backlog agreed.

Want these filed straight into Jira? If you connect the Atlassian integration (card above), I can create the epic and tasks for you directly next time.
