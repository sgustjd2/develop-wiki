---
checkedAt: 2026-11-29
latestVersion: v2.14.0
latestReleasedAt: 2026-11-24
versions:
  - version: v2.14.0
    releasedAt: 2026-11-24
    summary: 구글 클라우드 프로젝트 및 사용자 프로필에 대한 데이터 제어 기능과 컴플라이언스 검토 지원 기능이 추가되었다.
    breaking: false
    url: https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.14.0
  - version: v2.13.0
    releasedAt: 2026-11-23
    summary: 메시지 배치 생성 시 오류 코드를 추가하고 관리자 API에 외부 스토리지를 추가했다.
    breaking: false
    url: https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.13.0
  - version: v2.12.0
    releasedAt: 2026-11-20
    summary: 이미지 크기 초과 오류 코드를 추가하고 Bedrock 요청 시 사용자 프로필 ID를 본문에 포함하도록 수정했다.
    breaking: false
    url: https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.12.0
  - version: v2.11.0
    releasedAt: 2026-11-19
    summary: Admin API에 Claude Code 설정 및 오류가 추가되었고 쿼리 문자열 공백 인코딩 오류를 수정했다.
    breaking: false
    url: https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.11.0
  - version: v2.10.0
    releasedAt: 2026-11-17
    summary: 결제 정책 및 오류 코드 관련 API 기능이 추가되고 연결된 결제 거부 및 권한 관련 오류 코드가 추가되었다.
    breaking: true
    url: https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.10.0
security:
  - id: GHSA-q5f5-3gjm-7mfm (CVE-2026-34450)
    severity: unknown
    title: Insecure Default File Permissions in Local Filesystem Memory Tool
    affected: " >= 0.86.0, < 0.87.0"
    fixedIn: 0.87.0
    publishedAt: 2026-03-31
    url: https://github.com/anthropics/anthropic-sdk-python/security/advisories/GHSA-q5f5-3gjm-7mfm
  - id: GHSA-w828-4qhx-vxx3 (CVE-2026-34452)
    severity: unknown
    title: Memory Tool Path Validation Race Condition Allows Sandbox Escape
    affected: ">= 0.86.0, < 0.87.0"
    fixedIn: 0.87.0
    publishedAt: 2026-03-31
    url: https://github.com/anthropics/anthropic-sdk-python/security/advisories/GHSA-w828-4qhx-vxx3
---
