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
