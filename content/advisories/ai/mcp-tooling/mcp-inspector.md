---
checkedAt: 2026-11-29
latestVersion: 2.17.0
latestReleasedAt: 2026-11-27
versions:
  - version: 2.17.0
    releasedAt: 2026-11-27
    summary: 보안 취약점 해결을 위해 SSRF 가드에서 클라우드 메타데이터를 가리키는 특정 IPv6 주소를 차단하도록 수정했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/inspector/releases/tag/2.17.0
  - version: 1.0.7
    releasedAt: 2026-11-27
    summary: IPv6 주소 기반의 SSRF 취약점을 수정하고 서버 및 클라이언트 실행 시 필요한 의존성을 추가했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.7
  - version: 2.16.0
    releasedAt: 2026-11-18
    summary: 예산 초과 패턴 스키마 지정, 로드 실행 헤더에 대상 비율 표시, HTTP 쿠키 저장소 추가 및 SSE 데이터 크기 제한 기능을 추가했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/inspector/releases/tag/2.16.0
  - version: 1.0.6
    releasedAt: 2026-11-18
    summary: 악성 MCP 서버의 무제한 SSE 스트림으로 인한 프록시 충돌 취약점을 수정했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.6
  - version: 2.15.0
    releasedAt: 2026-11-12
    summary: 보안 취약점 4건을 수정하고 Docker 런타임 이미지를 더 작고 안전하게 개선했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/inspector/releases/tag/2.15.0
security:
  - id: GHSA-v2gx-m79c-pvxj
    severity: low
    title: OAuth destination guard does not recognize the NAT64 well-known prefix (64:ff9b::/96), letting a malicious MCP server reach cloud metadata on NAT64/DNS64 egress
    affected: ">= 2.0.0, <= 2.16.0"
    fixedIn: 2.17.0
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj
  - id: GHSA-3xgv-mvj6-g78r
    severity: unknown
    title: A malicious MCP server can crash the Inspector backend via an unbounded long-lived (GET event-stream) read, bypassing the GHSA-9w48 cap
    affected: ">= 2.7.0, <= 2.15.0"
    fixedIn: 2.16.0
    publishedAt: 2026-11-18
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-3xgv-mvj6-g78r
  - id: GHSA-fvg8-f358-w2c8
    severity: low
    title: "[fetchGuard.ts] CWE-918: Server-Side Request Forgery (SSRF)"
    affected: ">= 2.0.0, <= 2.14.0"
    fixedIn: 2.15.0
    publishedAt: 2026-11-12
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-fvg8-f358-w2c8
  - id: GHSA-pp85-586h-2m95
    severity: low
    title: "server.json import: declared environment-variable defaults change what the reviewed command runs (NODE_OPTIONS, npm_config_registry), outside the 2.14 launch pr"
    affected: = 2.14.0
    fixedIn: 2.15.0
    publishedAt: 2026-11-12
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-pp85-586h-2m95
  - id: GHSA-5572-x678-xmv8
    severity: unknown
    title: "[paths.ts] CWE-863 Authorization Bypass"
    affected: ">= 2.10.0, <= 2.14.0"
    fixedIn: 2.15.0
    publishedAt: 2026-11-12
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-5572-x678-xmv8
  - id: GHSA-9w48-x22j-rrm7
    severity: unknown
    title: A malicious MCP server can crash the Inspector proxy and all its sessions via an unbounded POST SSE response
    affected: ">= 2.0.0, <= 2.14.0"
    fixedIn: 2.15.0
    publishedAt: 2026-11-12
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-9w48-x22j-rrm7
  - id: GHSA-h9j8-vj8g-v3gg
    severity: unknown
    title: MCP App escapes its CSP by navigating its own frame
    affected: ">= 2.0.0, <= 2.13.0"
    fixedIn: 2.14.0
    publishedAt: 2026-11-05
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-h9j8-vj8g-v3gg
  - id: GHSA-rwv7-mh2c-ff2p
    severity: unknown
    title: Unvalidated runtimeArguments and identifier in server.json import & unvalidated URL scheme in web ElicitationUrlModalBody
    affected: ">= 2.0.0, <= 2.13.0"
    fixedIn: 2.14.0
    publishedAt: 2026-11-05
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-rwv7-mh2c-ff2p
  - id: GHSA-2fw8-7jmw-r937
    severity: unknown
    title: MCP Inspector can stall on a malicious tool output schema regex.
    affected: ">= 2.0.0, <= 2.13.0"
    fixedIn: 2.14.0
    publishedAt: 2026-11-04
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-2fw8-7jmw-r937
  - id: GHSA-m5pj-3536-3xcp
    severity: unknown
    title: MCP Inspector v2.7.0 — /api/fetch proxy has no size cap on the proxied response body (memory-exhaustion DoS)
    affected: ">= 2.0.0, <= 2.11.0"
    fixedIn: 2.12.0
    publishedAt: 2026-10-21
    url: https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-m5pj-3536-3xcp
---
