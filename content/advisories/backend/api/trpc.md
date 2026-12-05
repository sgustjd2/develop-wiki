---
checkedAt: 2026-12-06
latestVersion: v11.36.5
latestReleasedAt: 2026-12-05
versions:
  - version: v11.36.5
    releasedAt: 2026-12-05
    summary: openapi의 success envelope 헬퍼에 프로시저를 전달하도록 리팩토링했다.
    breaking: false
    url: https://github.com/trpc/trpc/releases/tag/v11.36.5
  - version: v11.36.4
    releasedAt: 2026-12-05
    summary: 에러 발생 시 성공 헤더가 직렬화되지 않는 문제와 AWS Lambda 어댑터의 경로 매개변수 읽기 오류를 수정했다.
    breaking: false
    url: https://github.com/trpc/trpc/releases/tag/v11.36.4
  - version: v11.36.3
    releasedAt: 2026-12-04
    summary: 헤더 값이 정의되지 않은 경우 클라이언트에서 제외하도록 수정했다.
    breaking: false
    url: https://github.com/trpc/trpc/releases/tag/v11.36.3
  - version: v11.36.2
    releasedAt: 2026-12-03
    summary: OpenAPI 응답에서 정의되지 않은 배열 및 튜플 요소에 null을 허용하도록 수정했다.
    breaking: false
    url: https://github.com/trpc/trpc/releases/tag/v11.36.2
  - version: v11.36.1
    releasedAt: 2026-12-03
    summary: AWS Lambda 어댑터에서 마지막 슬래시를 허용하도록 수정했다.
    breaking: false
    url: https://github.com/trpc/trpc/releases/tag/v11.36.1
security:
  - id: GHSA-wx68-jchj-87rh
    severity: high
    title: Unauthenticated WebSocket server crash via a malformed Host header or request path
    affected: ">= 11.0.0, < 11.29.11"
    fixedIn: 11.29.11
    publishedAt: 2026-11-23
    url: https://github.com/trpc/trpc/security/advisories/GHSA-wx68-jchj-87rh
  - id: GHSA-pmm4-m3wj-qm6r
    severity: unknown
    title: Prototype pollution in experimental_nextAppDirCaller
    affected: ">= 11.8.1, < 11.29.11"
    fixedIn: 11.29.11
    publishedAt: 2026-11-23
    url: https://github.com/trpc/trpc/security/advisories/GHSA-pmm4-m3wj-qm6r
  - id: GHSA-43p4-m455-4f4j (CVE-2025-68130)
    severity: high
    title: Possible prototype pollution in `experimental_nextAppDirCaller`
    affected: ">=10.27.0"
    fixedIn: 11.8.0, 10.45.3
    publishedAt: 2025-12-15
    url: https://github.com/trpc/trpc/security/advisories/GHSA-43p4-m455-4f4j
  - id: GHSA-pj3v-9cm8-gvj8 (CVE-2025-43855)
    severity: high
    title: tRPC 11 WebSocket DoS Vulnerability
    affected: v11.0.0
    fixedIn: v11.1.1
    publishedAt: 2025-04-24
    url: https://github.com/trpc/trpc/security/advisories/GHSA-pj3v-9cm8-gvj8
---
