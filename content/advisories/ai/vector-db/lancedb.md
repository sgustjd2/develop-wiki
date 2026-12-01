---
checkedAt: 2026-12-02
latestVersion: v0.42.1
latestReleasedAt: 2026-11-30
versions:
  - version: v0.42.1
    releasedAt: 2026-11-30
    summary: Blob V2 직접 읽기 기능을 0.42 버전으로 백포트하여 버그를 수정했다.
    breaking: false
    url: https://github.com/lancedb/lancedb/releases/tag/v0.42.1
  - version: v0.42.0
    releasedAt: 2026-11-30
    summary: SDK 정확성 수정을 0.42 버전으로 백포트하여 버그를 수정했다.
    breaking: false
    url: https://github.com/lancedb/lancedb/releases/tag/v0.42.0
security:
  - id: GHSA-x8v2-vj73-gfwm
    severity: high
    title: Arbitrary code execution when opening/querying a table whose embedding-function metadata names a remote-code model (trust_remote_code defaults to True)
    affected: <= 0.40.0
    fixedIn: ">=0.41.0"
    publishedAt: 2026-10-29
    url: https://github.com/lancedb/lancedb/security/advisories/GHSA-x8v2-vj73-gfwm
  - id: GHSA-jw4x-p897-vx6q
    severity: unknown
    title: Table name and namespace_path are interpolated into LanceDB Cloud REST URLs without validation or encoding, so "../" in a name rewrites the request route and es
    affected: < 0.40.0
    fixedIn: 0.40.0
    publishedAt: 2026-10-22
    url: https://github.com/lancedb/lancedb/security/advisories/GHSA-jw4x-p897-vx6q
---
