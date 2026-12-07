---
checkedAt: 2026-12-08
latestVersion: 26.8.2
latestReleasedAt: 2026-11-05
versions:
  - version: 26.8.2
    releasedAt: 2026-11-05
    summary: 보안 취약점 해결을 위해 인증 및 SAML 관련 보안 패치와 XSS 및 DoS 공격 방지 조치를 적용했다.
    breaking: false
    url: https://github.com/keycloak/keycloak/releases/tag/26.8.2
  - version: 26.8.1
    releasedAt: 2026-10-13
    summary: OIDC 및 관리자 권한 관련 보안 취약점 등 여러 보안 이슈를 해결했다.
    breaking: false
    url: https://github.com/keycloak/keycloak/releases/tag/26.8.1
  - version: 26.8.0
    releasedAt: 2026-10-01
    summary: OID4VCI 및 OID4VP를 통한 디지털 지갑 인증과 SCIM API를 활용한 사용자 프로비저닝 자동화 기능을 추가했다.
    breaking: false
    url: https://github.com/keycloak/keycloak/releases/tag/26.8.0
  - version: 26.7.5
    releasedAt: 2026-09-30
    summary: OIDC, SAML 및 의존성 관련 보안 취약점들을 수정했다.
    breaking: false
    url: https://github.com/keycloak/keycloak/releases/tag/26.7.5
  - version: 26.7.4
    releasedAt: 2026-09-16
    summary: 보안 취약점 수정과 Quarkus 업그레이드 및 성능 및 버그 등을 개선했다.
    breaking: false
    url: https://github.com/keycloak/keycloak/releases/tag/26.7.4
security:
  - id: GHSA-6qm4-x97f-55fh (CVE-2026-18963)
    severity: critical
    title: "Keycloak-services: unauthenticated account takeover via reset-credentials flow bypass"
    affected: ">= 26.0.0, < 26.4.15"
    fixedIn: 26.4.15
    publishedAt: 2026-11-19
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-6qm4-x97f-55fh
  - id: GHSA-xpwp-2pcm-8xq3 (CVE-2026-90997)
    severity: high
    title: Replay protection bypass leads to unauthorized access via database driver semantics mismatch
    affected: ">= 26.7.0, < 26.7.4"
    fixedIn: 26.7.4
    publishedAt: 2026-09-16
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-xpwp-2pcm-8xq3
  - id: GHSA-95cx-vmr5-3cmr (CVE-2026-16102)
    severity: high
    title: "Keycloak-services: keycloak-services: default dcr policy allows role forgery via user property mappers"
    affected: < 26.4.14
    fixedIn: 26.4.14
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-95cx-vmr5-3cmr
  - id: GHSA-hmr6-pxx9-552p (CVE-2026-16071)
    severity: unknown
    title: "Keycloak-services: keycloak-services: ldap entry-dn user search bypasses configured users dn boundary"
    affected: < 26.4.14
    fixedIn: 26.4.14
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-hmr6-pxx9-552p
  - id: GHSA-f8m4-v488-rmrm (CVE-2026-16443)
    severity: high
    title: "Keycloak-services: keycloak-services: saml broker metadata import disables response signature validation"
    affected: < 26.4.14
    fixedIn: 26.4.14
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-f8m4-v488-rmrm
  - id: GHSA-fgq2-hxm5-8xg2 (CVE-2026-16442)
    severity: high
    title: "Keycloak-services: keycloak-services: saml idp-initiated broker login bypasses link-only restriction"
    affected: < 26.4.14
    fixedIn: 26.4.14
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-fgq2-hxm5-8xg2
  - id: GHSA-3692-rrj9-24qw (CVE-2026-16100)
    severity: unknown
    title: "Keycloak-services: keycloak-services: unbounded metric cardinality in user event metrics via request-controlled error text"
    affected: < 26.6.5
    fixedIn: 26.6.5
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-3692-rrj9-24qw
  - id: GHSA-95rm-h7g9-rhcf (CVE-2026-15572)
    severity: high
    title: "Keycloak-services: keycloak-services: dcr protocol mapper type-swap policy bypass allows privilege escalation"
    affected: < 26.4.14
    fixedIn: 26.4.14
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-95rm-h7g9-rhcf
  - id: GHSA-2888-g6qc-w4mj (CVE-2026-15573)
    severity: high
    title: "Keycloak-services: keycloak-services: authorization bypass via unnormalized uri matching in pathmatcher"
    affected: < 26.4.14
    fixedIn: 26.4.14
    publishedAt: 2026-08-06
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-2888-g6qc-w4mj
  - id: GHSA-j97h-3f8r-mrjr (CVE-2026-11800)
    severity: high
    title: Authentication bypass via jwt algorithm confusion
    affected: < 26.6.4
    fixedIn: 26.6.4
    publishedAt: 2026-06-26
    url: https://github.com/keycloak/keycloak/security/advisories/GHSA-j97h-3f8r-mrjr
---
