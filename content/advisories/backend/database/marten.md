---
checkedAt: 2026-12-11
latestVersion: V10.0.0
latestReleasedAt: 2026-12-10
versions:
  - version: V10.0.0
    releasedAt: 2026-12-10
    summary: .NET 10 및 11을 지원하며 읽기 전용 명령어가 데이터베이스를 생성하지 않도록 변경되었다.
    breaking: false
    url: https://github.com/JasperFx/marten/releases/tag/V10.0.0
  - version: V9.64.0
    releasedAt: 2026-11-29
    summary: 데이터베이스 진행 상태 수정 방식과 데몬 모드 동작 및 Npgsql 로깅 및 특정 메서드 오류를 수정했다.
    breaking: false
    url: https://github.com/JasperFx/marten/releases/tag/V9.64.0
  - version: V9.63.0
    releasedAt: 2026-11-23
    summary: 애그리거트 읽기 시 이벤트가 중복 적용되거나 스냅샷이 잘못 저장되는 버그를 수정했다.
    breaking: false
    url: https://github.com/JasperFx/marten/releases/tag/V9.63.0
security:
  - id: GHSA-rfx3-98h7-v3xp (CVE-2026-75513)
    severity: critical
    title: SQL injection in Marten's LINQ provider via unescaped string literals
    affected: ">= 7.0.0, < 8.37.4"
    fixedIn: 8.37.4
    publishedAt: 2026-07-08
    url: https://github.com/JasperFx/marten/security/advisories/GHSA-rfx3-98h7-v3xp
  - id: GHSA-vmw2-qwm8-x84c (CVE-2026-45288)
    severity: critical
    title: injection in Marten full-text search regConfig parameter
    affected: <= 8.36
    fixedIn: ">= 8.37.0"
    publishedAt: 2026-05-09
    url: https://github.com/JasperFx/marten/security/advisories/GHSA-vmw2-qwm8-x84c
---
