---
checkedAt: 2026-12-10
latestVersion: v2.0.1
latestReleasedAt: 2026-11-20
versions:
  - version: v2.0.1
    releasedAt: 2026-11-20
    summary: 다양한 버그 수정과 함께 TIMESTAMPTZ_NS에서 TIMESTAMP로의 캐스트를 추가하고 parquet_can_have_nan 설정을 기본값으로 변경했다.
    breaking: false
    url: https://github.com/duckdb/duckdb/releases/tag/v2.0.1
  - version: v2.0.0
    releasedAt: 2026-10-21
    summary: 트리거 내 MERGE INTO 지원과 RETURNING 기능이 추가되었으며 decimal_average 함수가 새롭게 도입되었다.
    breaking: true
    url: https://github.com/duckdb/duckdb/releases/tag/v2.0.0
  - version: v1.5.6
    releasedAt: 2026-09-28
    summary: Top-N 윈도우 제거 및 UNNEST 푸시다운 등 다양한 버그를 수정하고 의존성을 업데이트했다.
    breaking: false
    url: https://github.com/duckdb/duckdb/releases/tag/v1.5.6
  - version: v1.5.5
    releasedAt: 2026-07-22
    summary: 보안 취약점 수정과 메모리 관리 및 데이터 읽기 오류 등 다양한 버그를 수정했다.
    breaking: false
    url: https://github.com/duckdb/duckdb/releases/tag/v1.5.5
  - version: v1.5.4
    releasedAt: 2026-06-17
    summary: 메모리 누수 및 크래시를 포함한 다양한 버그를 수정하고 실험적 기능을 추가했다.
    breaking: false
    url: https://github.com/duckdb/duckdb/releases/tag/v1.5.4
security:
  - id: GHSA-vmp8-hg63-v2hp (CVE-2025-64429)
    severity: unknown
    title: Vulnerabilities in DuckDB Encryption Crypto implementation
    affected: ">= 1.4.0"
    fixedIn: 1.4.2
    publishedAt: 2025-11-12
    url: https://github.com/duckdb/duckdb/security/advisories/GHSA-vmp8-hg63-v2hp
  - id: GHSA-w2gf-jxc9-pf2q (CVE-2024-41672)
    severity: unknown
    title: sniff_csv provides filesystem access even when enable_external_access is disabled
    affected: 1.0.0
    fixedIn: 1.1.0
    publishedAt: 2024-07-24
    url: https://github.com/duckdb/duckdb/security/advisories/GHSA-w2gf-jxc9-pf2q
  - id: GHSA-7q92-pph9-5686
    severity: unknown
    title: GitHub Actions expression injection vulnerability in CheckIssueForCodeFormatting workflow
    affected: no release version was affected
    publishedAt: 2024-07-23
    url: https://github.com/duckdb/duckdb/security/advisories/GHSA-7q92-pph9-5686
---
