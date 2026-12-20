---
checkedAt: 2026-12-21
latestVersion: v1.17.3
latestReleasedAt: 2026-12-02
versions:
  - version: v1.17.3
    releasedAt: 2026-12-02
    summary: 의존성을 업데이트하고 빌드에 사용되는 Go 버전을 1.26.11로 업그레이드했다.
    breaking: false
    url: https://github.com/hashicorp/terraform/releases/tag/v1.17.3
  - version: v1.17.2
    releasedAt: 2026-11-11
    summary: 대규모 HCP Terraform 쿼리 기반 구성 생성 성능을 개선하고 프로바이더 관련 사이클 오류와 로그 경고를 수정했다.
    breaking: false
    url: https://github.com/hashicorp/terraform/releases/tag/v1.17.2
  - version: v1.17.1
    releasedAt: 2026-10-28
    summary: 파일 쓰기 오류 시 원본 내용을 보존하고 스택 리소스의 모든 정책 결과를 보고하도록 수정했다.
    breaking: false
    url: https://github.com/hashicorp/terraform/releases/tag/v1.17.1
  - version: v1.16.7
    releasedAt: 2026-10-22
    summary: 스키마 테스트 시 중단된 값을 사용할 때 발생하는 패닉 현상을 수정하고 Go 1.26.10로 빌드 버전을 업데이트했다.
    breaking: false
    url: https://github.com/hashicorp/terraform/releases/tag/v1.16.7
  - version: v1.17.0
    releasedAt: 2026-10-21
    summary: 프로바이더 요구사항에 변수와 로컬을 지원하고 정책 기능이 정식 출시되었다.
    breaking: true
    url: https://github.com/hashicorp/terraform/releases/tag/v1.17.0
security:
  - id: GHSA-4rvg-555h-r626 (CVE-2019-19316)
    severity: high
    title: Cleartext transmission of Terraform state snapshots when using Azure backend with certain SAS tokens
    affected: < 0.12.17
    fixedIn: 0.12.17
    publishedAt: 2019-12-02
    url: https://github.com/hashicorp/terraform/security/advisories/GHSA-4rvg-555h-r626
---
