---
checkedAt: 2026-12-22
latestVersion: v3.8.3
latestReleasedAt: 2026-12-17
versions:
  - version: v3.8.3
    releasedAt: 2026-12-17
    summary: 보안 취약점을 수정하고 TLS 옵션 지원 및 로그 필드 추가 등 여러 버그를 해결했다.
    breaking: false
    url: https://github.com/traefik/traefik/releases/tag/v3.8.3
  - version: v3.7.23
    releasedAt: 2026-12-17
    summary: 보안 취약점을 수정하고 액세스 로그 필드 추가 및 TLS 관련 기능을 개선했다.
    breaking: false
    url: https://github.com/traefik/traefik/releases/tag/v3.7.23
  - version: v2.11.67
    releasedAt: 2026-12-17
    summary: 보안 취약점을 수정하고 lego와 docker CLI 의존성을 업데이트했으며 TCP 라우터의 TLS 핸드셰이크에 readTimeout을 적용했다.
    breaking: false
    url: https://github.com/traefik/traefik/releases/tag/v2.11.67
  - version: v3.8.2
    releasedAt: 2026-12-10
    summary: acme 및 plugins 의존성을 업데이트하고 tls 및 service 관련 옵션을 추가했다.
    breaking: false
    url: https://github.com/traefik/traefik/releases/tag/v3.8.2
  - version: v3.7.22
    releasedAt: 2026-12-10
    summary: TCP 및 서버 트랜스포트에 TLS 옵션 기능이 추가되었다.
    breaking: false
    url: https://github.com/traefik/traefik/releases/tag/v3.7.22
security:
  - id: GHSA-jh7r-pf92-7jp8
    severity: high
    title: "Compress middleware: unbounded Accept-Encoding parsing allows unauthenticated memory exhaustion"
    affected: ">= v3.0.2, <= v3.7.22"
    fixedIn: v3.7.23
    publishedAt: 2026-12-18
    url: https://github.com/traefik/traefik/security/advisories/GHSA-jh7r-pf92-7jp8
  - id: GHSA-h7j7-gm2j-mq6j
    severity: high
    title: "Kubernetes Ingress NGINX provider: forged X-Original-URL header bypasses auth-url external authentication"
    affected: ">= v3.5.0-rc1, <= v3.7.22"
    fixedIn: v3.7.23
    publishedAt: 2026-12-18
    url: https://github.com/traefik/traefik/security/advisories/GHSA-h7j7-gm2j-mq6j
  - id: GHSA-7vpc-68c2-vjw4
    severity: high
    title: Unbounded TLS handshake on TCP routers with TLS termination allows stalled connections
    affected: ">= v2.0.0, <= v2.11.66"
    fixedIn: v2.11.67
    publishedAt: 2026-12-18
    url: https://github.com/traefik/traefik/security/advisories/GHSA-7vpc-68c2-vjw4
  - id: GHSA-m3gr-xf9r-m4pm
    severity: high
    title: File provider silently disables client-certificate authentication when a CA file cannot be read
    affected: ">= v2.4.10, <= v2.11.64"
    fixedIn: v2.11.65
    publishedAt: 2026-12-11
    url: https://github.com/traefik/traefik/security/advisories/GHSA-m3gr-xf9r-m4pm
  - id: GHSA-h422-c34x-hh7w
    severity: high
    title: Entrypoint TLS options are shared by pointer across routers, so another provider's same-named option can replace an mTLS option
    affected: ">= v2.11.50, <= v2.11.64"
    fixedIn: v2.11.65
    publishedAt: 2026-12-09
    url: https://github.com/traefik/traefik/security/advisories/GHSA-h422-c34x-hh7w
  - id: GHSA-mr26-95m4-7g93
    severity: high
    title: WASM plugin mounts follow symbolic links and give the guest access to the host filesystem
    affected: ">= v3.7.0, <= v3.7.20"
    fixedIn: v3.7.21
    publishedAt: 2026-12-09
    url: https://github.com/traefik/traefik/security/advisories/GHSA-mr26-95m4-7g93
  - id: GHSA-wggr-xpvg-397w
    severity: high
    title: "Kubernetes providers: crossProviderNamespaces: [], documented as deny-all, is decoded as unset and allows every cross-provider reference"
    affected: ">= v2.11.46, <= v2.11.64"
    fixedIn: v2.11.65
    publishedAt: 2026-12-09
    url: https://github.com/traefik/traefik/security/advisories/GHSA-wggr-xpvg-397w
  - id: GHSA-42x2-976f-ph52
    severity: unknown
    title: Provider credentials exposed in debug logs, support dumps and anonymous usage statistics
    affected: ">= v3.0.0, <= v3.7.19"
    fixedIn: v3.7.20
    publishedAt: 2026-11-24
    url: https://github.com/traefik/traefik/security/advisories/GHSA-42x2-976f-ph52
  - id: GHSA-3rh5-223h-cpwr
    severity: high
    title: "Unauthenticated memory exhaustion: the Compress middleware's Brotli writer holds megabytes per response in flight, unbounded (the Brotli counterpart of GHSA-x5p"
    affected: ">= v3.0.0, <= v3.7.19"
    fixedIn: v3.7.20
    publishedAt: 2026-11-24
    url: https://github.com/traefik/traefik/security/advisories/GHSA-3rh5-223h-cpwr
  - id: GHSA-p956-6gvv-mxqp
    severity: high
    title: Incomplete fix for GHSA-hrpp-p4fc-wwf8 allows ForwardAuth NTLM authentication bypass via Proxy-Authorization
    affected: <= v2.11.61
    fixedIn: v2.11.62
    publishedAt: 2026-11-12
    url: https://github.com/traefik/traefik/security/advisories/GHSA-p956-6gvv-mxqp
---
