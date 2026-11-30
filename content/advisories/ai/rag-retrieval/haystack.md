---
checkedAt: 2026-12-01
latestVersion: v3.5.0
latestReleasedAt: 2026-11-10
versions:
  - version: v3.5.0
    releasedAt: 2026-11-10
    summary: OpenAI Decisions API를 활용한 세 가지 라우터와 에이전트용 구조화된 출력 기능이 추가되었다.
    breaking: false
    url: https://github.com/deepset-ai/haystack/releases/tag/v3.5.0
  - version: v2.31.1
    releasedAt: 2026-11-03
    summary: 보안 취약점 해결을 위해 anyio 4.14.2 이상과 certifi 2026.10.19 이상이 필요하다.
    breaking: false
    url: https://github.com/deepset-ai/haystack/releases/tag/v2.31.1
  - version: v3.4.1
    releasedAt: 2026-10-21
    summary: 보안 취약점 해결을 위해 certifi 버전을 2026.10.19 이상으로 요구한다.
    breaking: false
    url: https://github.com/deepset-ai/haystack/releases/tag/v3.4.1
  - version: v3.4.0
    releasedAt: 2026-10-15
    summary: Python 3.15를 지원하고 최소 지원 버전을 3.11로 변경했으며 도구 결과를 보존하는 새로운 압축 전략을 추가했다.
    breaking: false
    url: https://github.com/deepset-ai/haystack/releases/tag/v3.4.0
security:
  - id: GHSA-hx9v-6r9f-w677 (CVE-2024-41950)
    severity: low
    title: Insecure Jinja2 templates rendered in Haystack Components can lead to RCE
    affected: <=2.3.0
    fixedIn: ">=2.3.1"
    publishedAt: 2024-07-31
    url: https://github.com/deepset-ai/haystack/security/advisories/GHSA-hx9v-6r9f-w677
---
