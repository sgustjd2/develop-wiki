---
checkedAt: 2027-01-03
latestVersion: v1.7.40
latestReleasedAt: 2026-12-08
versions:
  - version: v1.7.40
    releasedAt: 2026-12-08
    summary: AspNetShutdownDetector의 조기 종료 감지 오류를 수정하고 조건부 RemoveFromQueue 옵션을 추가했다.
    breaking: false
    url: https://github.com/HangfireIO/Hangfire/releases/tag/v1.7.40
  - version: v1.7.39
    releasedAt: 2026-12-01
    summary: NuGet 패키지 참조 버전이 실제 버전이 아닌 0.0.0으로 설정된 문제를 수정했다.
    breaking: false
    url: https://github.com/HangfireIO/Hangfire/releases/tag/v1.7.39
  - version: v1.7.38
    releasedAt: 2026-11-30
    summary: 빌드 결과물에 코드 서명을 적용하고 NuGet 패키지 서명 검증을 요구하며 의존성 복구 시 packages.lock.json을 사용한다.
    breaking: false
    url: https://github.com/HangfireIO/Hangfire/releases/tag/v1.7.38
  - version: v1.8.25
    releasedAt: 2026-08-28
    summary: 대시보드 UI의 다양한 언어 번역 오류를 수정하고 SQL Server 저장소에 동기화를 제거하는 옵션을 추가했다.
    breaking: false
    url: https://github.com/HangfireIO/Hangfire/releases/tag/v1.8.25
  - version: v1.8.24
    releasedAt: 2026-07-16
    summary: 대시보드 UI에 러시아어 번역이 추가되었고 슬로우 로그가 차단된 확장 필터 실행을 감지할 수 있게 되었다.
    breaking: false
    url: https://github.com/HangfireIO/Hangfire/releases/tag/v1.8.24
security:
  - id: GHSA-7rq6-7gv8-c37h (CVE-2021-41238)
    severity: high
    title: Missing Authorization with Default Settings in Dashboard UI Regression in 1.7.25
    affected: 1.7.25
    fixedIn: 1.7.26
    publishedAt: 2021-11-02
    url: https://github.com/HangfireIO/Hangfire/security/advisories/GHSA-7rq6-7gv8-c37h
---
