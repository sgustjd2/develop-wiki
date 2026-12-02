---
checkedAt: 2026-12-03
latestVersion: v1.40.8
latestReleasedAt: 2026-11-30
versions:
  - version: v1.40.8
    releasedAt: 2026-11-30
    summary: REST 검색 오류 처리 개선 및 클래스 없는 엔드포인트 비활성화 설정이 추가되었다.
    breaking: true
    url: https://github.com/weaviate/weaviate/releases/tag/v1.40.8
  - version: v1.41.0
    releasedAt: 2026-11-23
    summary: 네임스페이스 기능이 강화되어 사용자 간 데이터 격리가 이루어지고 관련 오류 처리가 개선되었다.
    breaking: true
    url: https://github.com/weaviate/weaviate/releases/tag/v1.41.0
  - version: v1.40.7
    releasedAt: 2026-11-20
    summary: 재색인 중 필터 인덱스 정렬 및 집계 오류를 수정하고 클래스 없는 엔드포인트를 지원 중단한다.
    breaking: true
    url: https://github.com/weaviate/weaviate/releases/tag/v1.40.7
  - version: v1.40.6
    releasedAt: 2026-11-19
    summary: 재색인 속도 향상 및 오류 수정과 더불어 객체 목록 조회 성능을 개선했다.
    breaking: true
    url: https://github.com/weaviate/weaviate/releases/tag/v1.40.6
  - version: v1.39.17
    releasedAt: 2026-11-19
    summary: 재인덱싱 속도 향상 및 데이터 손실 버그를 수정하고 유지보수 모드 중 복제 기능을 개선했다.
    breaking: true
    url: https://github.com/weaviate/weaviate/releases/tag/v1.39.17
security:
  - id: GHSA-8697-479h-5mfp (CVE-2023-38976)
    severity: low
    title: Weaviate denial of service vulnerability
    affected: <1.20
    fixedIn: 1.20.6, 1.19.13, and 1.18.6
    publishedAt: 2023-08-22
    url: https://github.com/weaviate/weaviate/security/advisories/GHSA-8697-479h-5mfp
---
