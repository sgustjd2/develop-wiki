---
checkedAt: 2026-12-10
latestVersion: v26.11.15.10-stable
latestReleasedAt: 2026-12-09
versions:
  - version: v26.11.15.10-stable
    releasedAt: 2026-12-09
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/ClickHouse/ClickHouse/releases/tag/v26.11.15.10-stable
  - version: v26.10.26.15-stable
    releasedAt: 2026-12-09
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/ClickHouse/ClickHouse/releases/tag/v26.10.26.15-stable
  - version: v26.9.51.8-stable
    releasedAt: 2026-12-09
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/ClickHouse/ClickHouse/releases/tag/v26.9.51.8-stable
  - version: v26.8.60.11-lts
    releasedAt: 2026-12-09
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/ClickHouse/ClickHouse/releases/tag/v26.8.60.11-lts
  - version: v26.11.14.9-stable
    releasedAt: 2026-12-08
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/ClickHouse/ClickHouse/releases/tag/v26.11.14.9-stable
security:
  - id: GHSA-8j36-9622-f5cj
    severity: unknown
    title: ClickHouse HTTP header CRLF injection
    affected: < 23.7.6.111
    fixedIn: 23.7.6.111
    publishedAt: 2025-04-10
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-8j36-9622-f5cj
  - id: GHSA-5phv-x8x4-83x5 (CVE-2025-1385)
    severity: high
    title: CVE-2025-1385- Fail input validation in clickhouse-library-bridge API could lead to RCE
    affected: < 24.3.18.6
    fixedIn: 24.3.18.6
    publishedAt: 2025-03-20
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-5phv-x8x4-83x5
  - id: GHSA-432f-r822-j66f (CVE-2024-6873)
    severity: high
    title: Specially crafted request could caused undefined behavior which may lead to Remote Code Execution.
    affected: < v24.5.1.1763
    fixedIn: v24.5.1.1763
    publishedAt: 2024-08-01
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-432f-r822-j66f
  - id: GHSA-45h5-f7g3-gr8r (CVE-2024-22412)
    severity: low
    title: Role-based Access Control is bypassed when query caching is enabled.
    affected: < 24.0.2.54535
    fixedIn: ">= 24.0.2.54535"
    publishedAt: 2024-03-18
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-45h5-f7g3-gr8r
  - id: GHSA-5rmf-5g48-xv63 (CVE-2023-48704)
    severity: high
    title: Unauthenticated heap buffer overflow in Gorrila codec decompression
    affected: < v23.10.5.20
    fixedIn: v23.10.5.20
    publishedAt: 2023-12-18
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-5rmf-5g48-xv63
  - id: GHSA-qw9f-qv29-8938 (CVE-2023-48298)
    severity: unknown
    title: Unauthenticated Integer underflow leading to stack overflow in FPC codec decompression
    affected: < v23.10.4.25
    fixedIn: v23.10.4.25
    publishedAt: 2023-12-18
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-qw9f-qv29-8938
  - id: GHSA-g22g-p6q2-x39v (CVE-2023-47118)
    severity: high
    title: Heap buffer overflow in T64 codec decompression
    affected: < v23.10.2.13
    fixedIn: v23.10.2.13
    publishedAt: 2023-12-18
    url: https://github.com/ClickHouse/ClickHouse/security/advisories/GHSA-g22g-p6q2-x39v
---
