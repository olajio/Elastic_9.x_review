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
