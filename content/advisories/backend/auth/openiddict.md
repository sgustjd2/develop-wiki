---
checkedAt: 2026-12-08
latestVersion: 7.10.1
latestReleasedAt: 2026-12-03
versions:
  - version: 7.10.1
    releasedAt: 2026-12-03
    summary: 토큰 취소 중 발생하던 레이스 컨디션 보안 취약점과 SQLite 환경의 일괄 업데이트 오류를 수정했다.
    breaking: false
    url: https://github.com/openiddict/openiddict-core/releases/tag/7.10.1
  - version: 7.10.0
    releasedAt: 2026-11-29
    summary: 보안 취약점 수정을 위해 토큰 재사용 시 인증을 취소하며 대량 작업 시 동시성 체크 로직을 업데이트했다.
    breaking: false
    url: https://github.com/openiddict/openiddict-core/releases/tag/7.10.0
  - version: 7.9.0
    releasedAt: 2026-11-14
    summary: 보안 취약점 수정과 .NET 11 TFM 추가 및 모든 의존성을 최신 버전으로 업데이트했다.
    breaking: false
    url: https://github.com/openiddict/openiddict-core/releases/tag/7.9.0
  - version: 7.8.0
    releasedAt: 2026-11-03
    summary: HTTP 응답 압축 방식 제한 API와 민감 정보 로그 방지 기능이 추가되었으며 모든 의존성이 업데이트되었다.
    breaking: false
    url: https://github.com/openiddict/openiddict-core/releases/tag/7.8.0
security:
  - id: GHSA-7rcv-637m-gmc3
    severity: unknown
    title: Token invalidation bypass due to a race condition in the OpenIddict server stack
    affected: <7.10.1
    fixedIn: 7.10.1
    publishedAt: 2026-12-03
    url: https://github.com/openiddict/openiddict-core/security/advisories/GHSA-7rcv-637m-gmc3
  - id: GHSA-9g9r-8cxh-q5wq
    severity: high
    title: Remote code execution in the OpenIddict client system integration
    affected: <7.10.0
    fixedIn: 7.10.0
    publishedAt: 2026-11-29
    url: https://github.com/openiddict/openiddict-core/security/advisories/GHSA-9g9r-8cxh-q5wq
  - id: GHSA-46m5-h4wg-43f6
    severity: unknown
    title: Refresh token rotation bypass due to a race condition in the OpenIddict server stack
    affected: <7.10.0
    fixedIn: 7.10.0
    publishedAt: 2026-11-29
    url: https://github.com/openiddict/openiddict-core/security/advisories/GHSA-46m5-h4wg-43f6
  - id: GHSA-cxgj-hwwh-855g
    severity: unknown
    title: Authorization entry validation bypass in the OpenIddict validation stack
    affected: ">4.0.0,<7.9.0"
    fixedIn: 7.9.0
    publishedAt: 2026-11-14
    url: https://github.com/openiddict/openiddict-core/security/advisories/GHSA-cxgj-hwwh-855g
  - id: GHSA-925x-4h4v-2792
    severity: unknown
    title: Incorrect validation of client assertion audiences in the OpenIddict server stack
    affected: <7.7
    fixedIn: "7.7"
    publishedAt: 2026-09-06
    url: https://github.com/openiddict/openiddict-core/security/advisories/GHSA-925x-4h4v-2792
---
