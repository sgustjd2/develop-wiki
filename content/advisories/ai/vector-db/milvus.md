---
checkedAt: 2026-12-02
latestVersion: v3.0.7
latestReleasedAt: 2026-11-30
versions:
  - version: v3.0.7
    releasedAt: 2026-11-30
    summary: REST v2의 Base64 인코딩, FMINDEX 가속 정규식 필터링, Linux x86-64의 SVS 기본 적용 및 외부 테이블의 구조형 필드 지원 기능이 추가되었다.
    breaking: false
    url: https://github.com/milvus-io/milvus/releases/tag/v3.0.7
  - version: client/v3.0.1
    releasedAt: 2026-11-23
    summary: 배열 및 구조체 필드 지원과 행 단위 보안 기능이 추가되었으며 Go 버전이 1.25.0으로 업데이트되었다.
    breaking: true
    url: https://github.com/milvus-io/milvus/releases/tag/client/v3.0.1
  - version: v3.0.6
    releasedAt: 2026-11-11
    summary: 데이터 누락 버그를 수정하고 Array 필드 내 요소별 Null 및 Struct 하위 필드 기능을 추가했다.
    breaking: false
    url: https://github.com/milvus-io/milvus/releases/tag/v3.0.6
  - version: v2.6.27
    releasedAt: 2026-11-10
    summary: 쿼리 결과 오류와 BM25 통계 업데이트 및 재시작 실패 문제를 수정하고 두 가지 옵션을 추가했다.
    breaking: false
    url: https://github.com/milvus-io/milvus/releases/tag/v2.6.27
  - version: v3.0.5
    releasedAt: 2026-10-30
    summary: QueryCoord에 리소스 그룹별 로드 상태를 추가하고 메모리 사용량과 안정성을 개선했다.
    breaking: false
    url: https://github.com/milvus-io/milvus/releases/tag/v3.0.5
security:
  - id: GHSA-wmff-wfqp-j3gr
    severity: high
    title: Unauthenticated sensitive configuration disclosure through alternate key spellings on the management port
    affected: ">= 2.6.16, < 2.6.25"
    fixedIn: 2.6.25
    publishedAt: 2026-11-24
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-wmff-wfqp-j3gr
  - id: GHSA-v48h-wg8v-4qxq
    severity: critical
    title: Unauthenticated management endpoints allow configuration changes that disable authentication and compromise the cluster
    affected: ">= 2.6.16, < 2.6.25"
    fixedIn: 2.6.25
    publishedAt: 2026-11-24
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-v48h-wg8v-4qxq
  - id: GHSA-39xr-fgh7-mh3c
    severity: unknown
    title: Missing authorization on client telemetry administration APIs
    affected: ">= 3.0.0, < 3.0.4"
    fixedIn: 3.0.4
    publishedAt: 2026-10-28
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-39xr-fgh7-mh3c
  - id: GHSA-6hp9-pxpj-9f64
    severity: unknown
    title: Import-job status APIs disclose cross-database metadata
    affected: ">= 2.6.0, < 3.0.0"
    publishedAt: 2026-10-28
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-6hp9-pxpj-9f64
  - id: GHSA-gg6q-4562-83ww
    severity: high
    title: Missing authorization on the metrics-port legacy REST business API
    affected: ">= 2.6.10, < 2.6.25"
    fixedIn: 2.6.25
    publishedAt: 2026-10-28
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-gg6q-4562-83ww
  - id: GHSA-hr46-v5qw-wr2q
    severity: high
    title: Missing authentication and authorization on Milvus streaming gRPC endpoints
    affected: ">= 2.6.2, < 2.6.23"
    fixedIn: 2.6.23
    publishedAt: 2026-10-28
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-hr46-v5qw-wr2q
  - id: GHSA-9xrh-vcf6-jc93
    severity: unknown
    title: DescribeCollection cache and ID lookup bypass collection visibility checks
    affected: ">= 2.6.0, < 3.0.0"
    publishedAt: 2026-10-28
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-9xrh-vcf6-jc93
  - id: GHSA-cp38-9g49-9wvw
    severity: unknown
    title: Missing collection authorization on statistics and topology RPCs
    affected: ">= 2.6.0, < 3.0.0"
    publishedAt: 2026-10-28
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-cp38-9g49-9wvw
  - id: GHSA-jh4h-22hq-x74p
    severity: unknown
    title: Import bypasses collection-level RBAC and reads Milvus internal storage
    affected: < 2.6.25
    fixedIn: 2.6.25
    publishedAt: 2026-09-27
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-jh4h-22hq-x74p
  - id: GHSA-7ppg-37fh-vcr6 (CVE-2026-26190)
    severity: critical
    title: Unauthenticated Access to Restful API on Metrics Port (9091) Leads to Critical System Compromise
    affected: < 2.5.27
    fixedIn: 2.5.27
    publishedAt: 2026-02-11
    url: https://github.com/milvus-io/milvus/security/advisories/GHSA-7ppg-37fh-vcr6
---
