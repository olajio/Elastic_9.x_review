# TASK 07

**Summary:** [9.x][DDV] Review Duplicate Data View toolkit API calls, credentials and TLS connection on Kibana 9.x

**Issue Type:** Task
**Epic Link:** Elastic 9.x review: Dashboard Health Monitor, Duplicate Data View toolkit and Kibana Session State
**Component / script:** Duplicate Data View toolkit
**Blocked by:** Task 01
**Story points:** _estimate_
**Priority:** Medium (placeholder, adjust)
**Labels:** `elastic-9.x`, `duplicate-data-views`

**Description:**

`find_duplicate_dataviews.py`, `cleanup_duplicate_dataviews.py`, `shared_objects.py` and `dataview_rules.py` in [duplicate_data_views_mgt_toolkit](https://github.com/olajio/duplicate_data_views_mgt_toolkit) are written for Kibana 8.18. They list spaces, list data views per space, read each data view through the saved objects API (because `data_view/{id}` runs `field_caps`, which Kibana-only API keys are refused), find referencing objects with `_find`, export backups with `_export`, repoint references with saved-object updates and delete data views. The duplicate rule depends on the data view `name` attribute and on per-space reference counts.

**Acceptance Criteria:**

- A list of DDV's calls (endpoint, method, headers, privilege needed) is attached, each marked unchanged / deprecated / changed / removed / internal in 9.x with a link to the 9.x docs or release note
- The production-equivalent API key (data views and saved objects read/write, spaces read) is re-created on 9.x; any renamed or deprecated Kibana feature privileges are listed
- The DDV host completes a TLS handshake to the 9.x Kibana endpoint with certificate verification on (and `--no-verify-ssl` still behaves as documented); OpenSSL/Python/`requests` versions are recorded
- Every call in DDV's list is made on 9.x with the production-equivalent API key and returns the response shape the code expects (fields: `id`, `title`, `name`, `timeFieldName`, `namespaces`, `references`)
- `GET /s/<space>/api/saved_objects/index-pattern/<id>` still works with a Kibana-only API key on 9.x (or the replacement is identified)
- `_find` paging, `per_page` limits and `hasReference` filtering return the same reference counts on 9.x as on 8.x for the same data
- Any deprecation warnings returned by the Saved Objects API on 9.x are recorded, with a note on which calls need moving to a public replacement
- `python -m pytest tests` passes, and fixtures (e.g. `tests/fixtures/self_service_agency_dashboard.json`) are checked against a real 9.x export; differences are listed

GitHub tracking copy: https://github.com/olajio/Elastic_9.x_review/issues/10
