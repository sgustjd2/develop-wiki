---
checkedAt: 2026-12-09
latestVersion: v26.2.0
latestReleasedAt: 2026-03-20
versions:
  - version: v26.2.0
    releasedAt: 2026-03-20
    summary: 이메일 오류, 인덱스 누락, 로그인 이벤트 속성, API 설정의 OIDC 연동, SQL NULL 처리 등 다양한 버그를 수정했다.
    breaking: false
    url: https://github.com/ory/kratos/releases/tag/v26.2.0
  - version: v25.4.0
    releasedAt: 2025-11-07
    summary: SMS를 통한 비밀번호 없는 인증과 복구 기능을 추가하고 SAML 및 OIDC 지원을 확대했다.
    breaking: true
    url: https://github.com/ory/kratos/releases/tag/v25.4.0
  - version: v1.3.1
    releasedAt: 2024-10-28
    summary: 안드로이드 패스키 검증 기능과 WebAuthn/Passkey 교환 시 사용되는 Android APK 오리진 지원 기능이 추가되었다.
    breaking: false
    url: https://github.com/ory/kratos/releases/tag/v1.3.1
  - version: v1.3.0
    releasedAt: 2024-09-26
    summary: 식별자 우선 인증 기능과 OIDC 계정 연결 UI 개선 및 Salesforce 연동을 추가했다.
    breaking: true
    url: https://github.com/ory/kratos/releases/tag/v1.3.0
  - version: v1.2.0
    releasedAt: 2024-06-05
    summary: 2단계 등록 기능과 패스키의 레지던트 키 지원 및 트위터·링크드인 로그인이 추가되었다.
    breaking: true
    url: https://github.com/ory/kratos/releases/tag/v1.2.0
security:
  - id: GHSA-hgx2-28f8-6g2r (CVE-2026-33503)
    severity: high
    title: SQL injection via forged pagination tokens
    affected: v25.4.0
    fixedIn: v26.2.0
    publishedAt: 2026-03-20
    url: https://github.com/ory/kratos/security/advisories/GHSA-hgx2-28f8-6g2r
  - id: GHSA-wc43-73w7-x2f5 (CVE-2024-45042)
    severity: unknown
    title: Setting `highest_available` does not properly respect code + mfa credentials
    affected: <=1.2.0
    fixedIn: 1.3.0
    publishedAt: 2024-09-26
    url: https://github.com/ory/kratos/security/advisories/GHSA-wc43-73w7-x2f5
---
