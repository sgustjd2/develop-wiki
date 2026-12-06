---
checkedAt: 2026-12-07
latestVersion: 1.8.0
latestReleasedAt: 2026-11-03
versions:
  - version: 1.8.0
    releasedAt: 2026-11-03
    summary: Python 3.11 이상을 사용하며 JWE, JWS, JWT 관련 보안 버그를 수정했다.
    breaking: false
    url: https://github.com/authlib/joserfc/releases/tag/1.8.0
  - version: 1.7.7
    releasedAt: 2026-10-19
    summary: jwk의 oct 임포트 시 비대칭 공개 키를 거부하도록 수정했다.
    breaking: false
    url: https://github.com/authlib/joserfc/releases/tag/1.7.7
  - version: 1.7.6
    releasedAt: 2026-10-18
    summary: compact 값 크기 검증, CI 토큰 권한 제한, JWE 데이터 크기 제한, JWK 동등성 처리, JWT 클레임 오류 보고 및 jti 값 형식을 수정했다.
    breaking: false
    url: https://github.com/authlib/joserfc/releases/tag/1.7.6
  - version: 1.7.5
    releasedAt: 2026-08-29
    summary: JWERegistry에 max_recipients를 추가하고 KeySet.import_key_set에서 알 수 없는 kty를 무시하도록 수정했다.
    breaking: false
    url: https://github.com/authlib/joserfc/releases/tag/1.7.5
  - version: 1.7.4
    releasedAt: 2026-07-19
    summary: 빈 서명으로 verify_general_json을 우회하는 버그를 수정하고 암호화 키가 없을 때 DecodeError를 발생시킨다.
    breaking: false
    url: https://github.com/authlib/joserfc/releases/tag/1.7.4
security:
  - id: GHSA-vvgp-wfq3-pjxj
    severity: high
    title: joserfc OctKey accepts DER-encoded RSA public keys as HMAC secrets (key-type confusion enables HS256 forgery)
    affected: =1.7.5
    fixedIn: 1.7.7
    publishedAt: 2026-11-03
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-vvgp-wfq3-pjxj
  - id: GHSA-mcm9-p458-pjmc
    severity: low
    title: List-valued jti is accepted by exact-value JWT claim validation
    affected: ">= 1.7.3, <= 1.7.5"
    fixedIn: 1.7.6
    publishedAt: 2026-11-03
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-mcm9-p458-pjmc
  - id: GHSA-hwgg-pgp5-r4ch
    severity: high
    title: JWE JSON aad segment is decoded with no size limit, bypassing every other JWERegistry cap
    affected: <= 1.7.5
    fixedIn: 1.7.6
    publishedAt: 2026-11-03
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-hwgg-pgp5-r4ch
  - id: GHSA-9pg5-8c7x-5hfx (CVE-2026-119284)
    severity: unknown
    title: Compact JWS size guard allocates attacker-controlled segments before rejection
    affected: <= 1.7.4
    fixedIn: 1.7.5
    publishedAt: 2026-10-06
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-9pg5-8c7x-5hfx
  - id: GHSA-jpxq-7h8p-2q76 (CVE-2026-119283)
    severity: high
    title: Unbounded JWE General JSON `recipients` Array Leads to CPU Exhaustion (DoS) via Repeated RSA Private-Key Decryption in `joserfc`
    affected: 1.7.4
    fixedIn: 1.7.5
    publishedAt: 2026-10-06
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-jpxq-7h8p-2q76
  - id: GHSA-4pp3-559j-c5c2 (CVE-2026-102946)
    severity: critical
    title: JWS signature verification bypass via empty signatures array in jws.deserialize_json
    affected: 1.7.3
    fixedIn: 1.7.4
    publishedAt: 2026-09-09
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-4pp3-559j-c5c2
  - id: GHSA-r74j-q665-7rpj (CVE-2026-75509)
    severity: unknown
    title: joserfc accepts array-typed single-string claims (iss/sub/jti) , issuer-validation bypass
    affected: <=1.7.2
    fixedIn: 1.7.3
    publishedAt: 2026-08-18
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-r74j-q665-7rpj
  - id: GHSA-5jhw-7jv7-qcqq (CVE-2026-62995)
    severity: low
    title: joserfc accepts JWT with padding, leading to JWT malleability
    affected: <=1.7.1
    fixedIn: 1.7.2
    publishedAt: 2026-07-13
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-5jhw-7jv7-qcqq
  - id: GHSA-gg9x-qcx2-xmrh (CVE-2026-49852)
    severity: high
    title: "joserfc: HS256/HS384/HS512 verify accepts empty/nil HMAC key (cross-language sibling of CVE-2026-45363)"
    affected: <= 1.6.7
    fixedIn: 1.6.8
    publishedAt: 2026-05-29
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-gg9x-qcx2-xmrh
  - id: GHSA-wphv-vfrh-23q5 (CVE-2026-48990)
    severity: unknown
    title: RFC7797 b64=false JWS payloads bypass JWSRegistry payload-size limits during deserialization
    affected: ">= 1.3.4, <= 1.6.5"
    fixedIn: 1.6.7
    publishedAt: 2026-05-24
    url: https://github.com/authlib/joserfc/security/advisories/GHSA-wphv-vfrh-23q5
---
