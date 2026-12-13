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
