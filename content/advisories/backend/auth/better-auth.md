---
checkedAt: 2026-12-07
latestVersion: v1.7.29
latestReleasedAt: 2026-11-28
versions:
  - version: v1.7.29
    releasedAt: 2026-11-28
    summary: 인증 관련 함수 사용 시 null 값을 처리하도록 코드를 수정해야 한다.
    breaking: false
    url: https://github.com/better-auth/better-auth/releases/tag/v1.7.29
  - version: v1.7.28
    releasedAt: 2026-11-24
    summary: Drizzle 어댑터 충돌 및 OTP 중복 요청 오류와 세션 취소 관련 버그를 수정했다.
    breaking: false
    url: https://github.com/better-auth/better-auth/releases/tag/v1.7.28
  - version: v1.7.27
    releasedAt: 2026-11-20
    summary: client_uri의 originBoundFields 기본값이 post_logout_redirect_uris로 변경되었다.
    breaking: false
    url: https://github.com/better-auth/better-auth/releases/tag/v1.7.27
  - version: v1.6.35
    releasedAt: 2026-11-19
    summary: Convex처럼 업데이트 데이터에서 계정 ID를 거부하는 어댑터에서 리프레시 토큰이 회전된 토큰을 저장하지 못하던 버그를 수정했다.
    breaking: false
    url: https://github.com/better-auth/better-auth/releases/tag/v1.6.35
  - version: v1.7.26
    releasedAt: 2026-11-18
    summary: 소셜 로그인 시 커스텀 값을 저장하는 옵션과 카카오 ID 토큰 로그인을 추가하고 만료된 인증값 및 보안 관련 버그를 수정했다.
    breaking: false
    url: https://github.com/better-auth/better-auth/releases/tag/v1.7.26
security:
  - id: GHSA-g95c-wqvr-8c3j
    severity: unknown
    title: "better-auth: Admin roles with user:update can change another user's phone number"
    affected: < 1.7.16
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-g95c-wqvr-8c3j
  - id: GHSA-4wq4-2ppv-q3hg
    severity: critical
    title: "@better-auth/expo: Authorization proxy can sign values it did not issue"
    affected: ">= 1.4.0-beta.6, < 1.7.16"
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-4wq4-2ppv-q3hg
  - id: GHSA-9hm7-xhfp-cx58
    severity: unknown
    title: "better-auth: OAuth sign-in can treat an unverified provider email as verified"
    affected: ">= 0.4.9, < 1.7.16"
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-9hm7-xhfp-cx58
  - id: GHSA-48c2-w96j-mv3m
    severity: unknown
    title: "@better-auth/kysely-adapter: MySQL serial IDs can return another request's record"
    affected: ">= 1.5.0-beta.9, < 1.7.16"
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-48c2-w96j-mv3m
  - id: GHSA-2f9c-7xj7-gh55
    severity: unknown
    title: "better-auth: Email OTP attempt limit can be raced and codes are loosely bound to addresses"
    affected: ">= 1.3.7, < 1.7.16"
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-2f9c-7xj7-gh55
  - id: GHSA-hwq2-v29r-p69r
    severity: unknown
    title: "better-auth: Email-change links stay valid after the address changes hands"
    affected: ">= 1.4.0, < 1.7.16"
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-hwq2-v29r-p69r
  - id: GHSA-9p5w-h4pr-fcrc
    severity: high
    title: "@better-auth/electron: Desktop sign-in can return the server secret and skip two-factor"
    affected: ">= 1.5.0-beta.12, < 1.7.16"
    fixedIn: 1.7.16
    publishedAt: 2026-11-03
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-9p5w-h4pr-fcrc
  - id: GHSA-44jh-23m7-hpcf
    severity: low
    title: "@better-auth/drizzle-adapter: Concurrent requests can exceed rate limits on PostgreSQL"
    affected: ">= 1.6.17, < 1.7.7"
    fixedIn: 1.7.7
    publishedAt: 2026-09-30
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-44jh-23m7-hpcf
  - id: GHSA-965c-763c-88jm (CVE-2026-114607)
    severity: critical
    title: "better-auth: OAuth state can be used as a Magic Link to sign in as another user"
    affected: ">= 1.4.0-beta.18, < 1.7.7"
    fixedIn: 1.7.7
    publishedAt: 2026-09-30
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-965c-763c-88jm
  - id: GHSA-mx9r-x6ww-qjw9
    severity: high
    title: "@better-auth/sso: Personal SSO providers can sign in as another provider's users"
    affected: ">= 1.7.0-rc.2, < 1.7.0"
    fixedIn: 1.7.3
    publishedAt: 2026-09-29
    url: https://github.com/better-auth/better-auth/security/advisories/GHSA-mx9r-x6ww-qjw9
---
