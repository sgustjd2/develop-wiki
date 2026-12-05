---
checkedAt: 2026-12-06
latestVersion: v1.9.11
latestReleasedAt: 2026-12-02
versions:
  - version: v1.9.11
    releasedAt: 2026-12-02
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/authlib/authlib/releases/tag/v1.9.11
  - version: v1.9.10
    releasedAt: 2026-11-20
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/authlib/authlib/releases/tag/v1.9.10
  - version: v1.9.9
    releasedAt: 2026-11-17
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/authlib/authlib/releases/tag/v1.9.9
  - version: v1.9.8
    releasedAt: 2026-11-16
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/authlib/authlib/releases/tag/v1.9.8
  - version: v1.9.7
    releasedAt: 2026-11-16
    summary: 릴리스 노트 없음
    breaking: false
    url: https://github.com/authlib/authlib/releases/tag/v1.9.7
security:
  - id: GHSA-vg67-6p2g-mfhc
    severity: high
    title: "Dynamic client registration accepts javascript: URLs in client_uri, tos_uri and policy_uri"
    affected: ">= 0.13, < 1.9.11"
    fixedIn: 1.9.11
    publishedAt: 2026-12-02
    url: https://github.com/authlib/authlib/security/advisories/GHSA-vg67-6p2g-mfhc
  - id: GHSA-2c3j-qwxw-7hg9
    severity: unknown
    title: OAuth2Client.fetch_token(authorization_response=...) skips the state check when the callback has no code and falls back to the client_credentials grant (login C
    affected: ">= 0.13, <= 1.9.11"
    fixedIn: 1.9.11
    publishedAt: 2026-12-02
    url: https://github.com/authlib/authlib/security/advisories/GHSA-2c3j-qwxw-7hg9
  - id: GHSA-j9px-qhmf-w8c3
    severity: high
    title: Authlib removes validate hooks from the caller's claims_options, so an application's custom ID token claim check only runs for the first token (OIDC provider al
    affected: ">= 1.7.0, < 1.9.11"
    fixedIn: 1.9.11
    publishedAt: 2026-12-02
    url: https://github.com/authlib/authlib/security/advisories/GHSA-j9px-qhmf-w8c3
  - id: GHSA-7j7q-pr24-2r3f
    severity: high
    title: "authlib.jose: JWS JSON deserialization verifies an unbounded number of `signatures`, each re-hashing the full payload (CPU DoS)"
    affected: ">= 1.0.0, < 1.9.11"
    fixedIn: 1.9.11,
    publishedAt: 2026-12-02
    url: https://github.com/authlib/authlib/security/advisories/GHSA-7j7q-pr24-2r3f
  - id: GHSA-xjwv-fw68-2chh
    severity: unknown
    title: Confidential clients can authenticate with their client_id only on endpoints that accept the none method
    affected: ">= 1.0.0, <= 1.9.8"
    fixedIn: 1.9.9
    publishedAt: 2026-11-17
    url: https://github.com/authlib/authlib/security/advisories/GHSA-xjwv-fw68-2chh
  - id: GHSA-5mqf-4prf-9r2m
    severity: unknown
    title: 'authlib.jose ECDH-1PU+A*KW: decryption accepts any "enc", so a co-recipient can forge messages that other recipients accept as sent by the original sender'
    affected: ">= 1.0.0, < 1.9.8"
    fixedIn: 1.9.8
    publishedAt: 2026-11-16
    url: https://github.com/authlib/authlib/security/advisories/GHSA-5mqf-4prf-9r2m
  - id: GHSA-4gjv-v7fq-ghfp
    severity: unknown
    title: OAuth 1.0 server accepts HMAC-SHA1 / PLAINTEXT signatures made with an empty client secret, allowing impersonation of RSA-SHA1 clients
    affected: < 1.9.8
    fixedIn: 1.9.8
    publishedAt: 2026-11-16
    url: https://github.com/authlib/authlib/security/advisories/GHSA-4gjv-v7fq-ghfp
  - id: GHSA-8cj9-p42v-64gg
    severity: high
    title: "authlib.jose: unbounded JWE JSON `recipients` array forces one RSA private-key decryption per entry (CPU DoS)"
    affected: ">= 1.0.0, < 1.9.7"
    fixedIn: 1.9.7
    publishedAt: 2026-11-16
    url: https://github.com/authlib/authlib/security/advisories/GHSA-8cj9-p42v-64gg
  - id: GHSA-cg3f-7pqx-v33v
    severity: unknown
    title: IDJAGGrant accepts a key-bound ID-JAG without proof of possession
    affected: ">= 1.9.0, < 1.9.6"
    fixedIn: 1.9.6
    publishedAt: 2026-11-14
    url: https://github.com/authlib/authlib/security/advisories/GHSA-cg3f-7pqx-v33v
  - id: GHSA-9qr6-8289-9j56
    severity: unknown
    title: ID-JAG grant resolves the user from sub alone, so one trusted IdP can obtain tokens for another organization's users
    affected: ">= 1.9.0, <= 1.9.3"
    fixedIn: 1.9.4
    publishedAt: 2026-11-04
    url: https://github.com/authlib/authlib/security/advisories/GHSA-9qr6-8289-9j56
---
