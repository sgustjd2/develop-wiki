---
checkedAt: 2026-12-09
latestVersion: v14.1.0
latestReleasedAt: 2026-11-06
versions:
  - version: v14.1.0
    releasedAt: 2026-11-06
    summary: FIDO 편의성 메타데이터 서비스를 지원하고 인증 시 유효하지 않은 RPID 및 Origin에 대해 에러를 발생시킨다.
    breaking: false
    url: https://github.com/MasterKale/SimpleWebAuthn/releases/tag/v14.1.0
  - version: v14.0.3
    releasedAt: 2026-09-25
    summary: PQC 지원 여부 확인 시점을 지연시켜 Node의 PQC 경고 발생 시점을 늦췄다.
    breaking: false
    url: https://github.com/MasterKale/SimpleWebAuthn/releases/tag/v14.0.3
  - version: v14.0.2
    releasedAt: 2026-09-13
    summary: 서버의 보안 취약점을 수정하고 인증서 폐기 로직을 개선했다.
    breaking: false
    url: https://github.com/MasterKale/SimpleWebAuthn/releases/tag/v14.0.2
  - version: v14.0.1
    releasedAt: 2026-09-05
    summary: PQC 알고리즘을 사용하는 인증서 문구의 검증 기능이 추가되었다.
    breaking: false
    url: https://github.com/MasterKale/SimpleWebAuthn/releases/tag/v14.0.1
  - version: v14.0.0
    releasedAt: 2026-09-02
    summary: 서버에서 PQC 알고리즘을 지원하고 브라우저에 sendSignal 메서드를 추가했으며 Node.js 22.x 및 Deno 2.4.x 이상으로 최소 지원 버전을 높였다.
    breaking: true
    url: https://github.com/MasterKale/SimpleWebAuthn/releases/tag/v14.0.0
security:
  - id: GHSA-j3h4-m3m2-7p7j
    severity: unknown
    title: Untrusted WebAuthn attestation certificates can trigger server-side HTTP requests
    affected: 14.0.1
    fixedIn: 14.0.2
    publishedAt: 2026-09-13
    url: https://github.com/MasterKale/SimpleWebAuthn/security/advisories/GHSA-j3h4-m3m2-7p7j
  - id: GHSA-2g3p-m8c9-hhwh
    severity: unknown
    title: Rejected WebAuthn registrations can poison the process-wide CRL cache
    affected: 14.0.1
    fixedIn: 14.0.2
    publishedAt: 2026-09-13
    url: https://github.com/MasterKale/SimpleWebAuthn/security/advisories/GHSA-2g3p-m8c9-hhwh
  - id: GHSA-6hxq-p678-4hr2
    severity: low
    title: Registration verification does not sufficiently ensure that attestation certificates chain to a trust anchor
    affected: < 13.3.1
    fixedIn: 13.3.2
    publishedAt: 2026-06-24
    url: https://github.com/MasterKale/SimpleWebAuthn/security/advisories/GHSA-6hxq-p678-4hr2
---
