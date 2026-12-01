---
checkedAt: 2026-12-02
latestVersion: v1.20.3
latestReleasedAt: 2026-12-01
versions:
  - version: v1.20.3
    releasedAt: 2026-12-01
    summary: 희소 벡터 및 필터 검색 속도를 개선하고 데이터 삭제 및 복구 관련 버그를 수정했다.
    breaking: false
    url: https://github.com/qdrant/qdrant/releases/tag/v1.20.3
  - version: v1.20.2
    releasedAt: 2026-11-16
    summary: 동일 필터 배치 검색 속도를 개선하고 HNSW 그래프 구축 알고리즘 기본값을 변경했으며 클러스터 참여 버그를 수정했다.
    breaking: false
    url: https://github.com/qdrant/qdrant/releases/tag/v1.20.2
  - version: v1.20.1
    releasedAt: 2026-11-13
    summary: HNSW 그래프 구축 및 필터 검색 속도를 개선하고 여러 버그를 수정했다.
    breaking: false
    url: https://github.com/qdrant/qdrant/releases/tag/v1.20.1
  - version: v1.20.0
    releasedAt: 2026-10-22
    summary: BM25 스코어링, 새로운 벡터 데이터 타입, 중첩 인덱스 및 코드 토크나이저가 추가되었다.
    breaking: false
    url: https://github.com/qdrant/qdrant/releases/tag/v1.20.0
  - version: v1.19.2
    releasedAt: 2026-10-05
    summary: 업서트 속도 향상, 검색 성능 개선, GCS 및 Azure Blob 지원 등 성능 최적화와 기능이 추가되었다.
    breaking: true
    url: https://github.com/qdrant/qdrant/releases/tag/v1.19.2
security:
  - id: GHSA-frc7-44gm-99qq
    severity: critical
    title: Internal gRPC API does not require authentication by default in distributed mode
    affected: < 1.20.0
    fixedIn: 1.20.0
    publishedAt: 2026-10-22
    url: https://github.com/qdrant/qdrant/security/advisories/GHSA-frc7-44gm-99qq
  - id: GHSA-3gph-6c29-p29v
    severity: high
    title: Read-only API key and JWTs accepted on internal gRPC API when enforce_internal_auth is enabled
    affected: ">= 1.18.0, < 1.19.2"
    fixedIn: 1.19.2
    publishedAt: 2026-10-05
    url: https://github.com/qdrant/qdrant/security/advisories/GHSA-3gph-6c29-p29v
  - id: GHSA-f632-vm87-2m2f (CVE-2026-25628)
    severity: high
    title: Arbitrary file write via `/logger` endpoint
    affected: ">= 1.9.3, < 1.15.6"
    fixedIn: 1.15.6
    publishedAt: 2026-02-05
    url: https://github.com/qdrant/qdrant/security/advisories/GHSA-f632-vm87-2m2f
---
