# TASK 09

**Summary:** [9.x][KSS] Review Kibana Session State script: settings API, credentials and TLS connection on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State
**Component / script:** Kibana Session State script
**Blocked by:** Task 01
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `kibana-session-state`

**Description:**

`reset_kibana_state_session.sh` in [reset_kibana_state_session](https://github.com/olajio/reset_kibana_state_session) lists all spaces (`GET /api/spaces/space`), reads `GET /s/<space>/api/kibana/settings`, and sets `POST /s/<space>/api/kibana/settings/state:storeInSessionStorage` to `false`. The `/api/kibana/settings` routes are not part of Kibana's documented public API, so they are the most exposed to Kibana 9.0's internal-API restriction. We also need to know whether the setting, its default and the underlying problem (“Unable to completely restore the URL”) still exist in 9.x — the upgrade may make the script unnecessary, or necessary again.

**Acceptance Criteria:**

- A list of KSS's calls (`GET /api/spaces/space`, settings GET/POST; headers `kbn-xsrf`, `Authorization: ApiKey` or basic auth) is attached, each marked unchanged / deprecated / changed / removed / internal in 9.x with a link to the 9.x docs or release note
- Both API-key and basic-auth credentials from AWS Secrets Manager work against 9.x; the privilege needed to change advanced settings in every space is confirmed
- `curl` on the AAP appserver completes a TLS handshake to the 9.x Kibana endpoint with `--cacert`; OpenSSL/curl versions are recorded
- On 9.x with the production-equivalent credential, the settings GET and POST calls are tested in the default space and a non-default space; response codes and bodies are recorded
- If 9.x rejects the routes (e.g. as internal), a supported alternative is identified and documented (public API, saved-object update of the `config` object, or another method), with the trade-offs
- It is confirmed whether `state:storeInSessionStorage` still exists in 9.x, its default value, and whether user values set on 8.x survive the upgrade
- It is confirmed whether the 'Unable to completely restore the URL' error still reproduces on 9.x after an upgrade with the setting `true`
- A recommendation is recorded: keep the script as is, change it, or retire it after the upgrade

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/12
