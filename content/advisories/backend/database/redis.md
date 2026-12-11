---
checkedAt: 2026-12-12
latestVersion: 8.12.2
latestReleasedAt: 2026-12-08
versions:
  - version: 8.12.2
    releasedAt: 2026-12-08
    summary: Lua 디버거와 Sentinel 및 ACL 보안 취약점과 Vector Set의 서버 충돌 버그를 수정했다.
    breaking: false
    url: https://github.com/redis/redis/releases/tag/8.12.2
  - version: 8.10.5
    releasedAt: 2026-12-08
    summary: 사용자 삭제 또는 인증 취소 후에도 대기 중인 명령어가 default 사용자로 실행되는 보안 문제를 수정했다.
    breaking: false
    url: https://github.com/redis/redis/releases/tag/8.10.5
  - version: 8.8.6
    releasedAt: 2026-12-08
    summary: 사용자 삭제 또는 인증 취소 후에도 대기 중인 명령어가 default 사용자로 실행되는 보안 문제를 수정했다.
    breaking: false
    url: https://github.com/redis/redis/releases/tag/8.8.6
  - version: 8.6.10
    releasedAt: 2026-12-08
    summary: 사용자 삭제 또는 인증 취소 후에도 대기 중인 명령어가 default 사용자로 실행되는 보안 문제를 수정했다.
    breaking: false
    url: https://github.com/redis/redis/releases/tag/8.6.10
  - version: 8.4.10
    releasedAt: 2026-12-08
    summary: 사용자 삭제 또는 인증 취소 후에도 대기 중인 명령어가 default 사용자로 실행되는 보안 문제를 수정했다.
    breaking: false
    url: https://github.com/redis/redis/releases/tag/8.4.10
security:
  - id: GHSA-c8h9-259x-jff4 (CVE-2026-25243)
    severity: high
    title: Invalid Memory Access in Redis RESTORE Command May Lead to Remote Code Execution
    affected: All
    fixedIn: TBD
    publishedAt: 2026-05-05
    url: https://github.com/redis/redis/security/advisories/GHSA-c8h9-259x-jff4
  - id: GHSA-8ghh-qpmp-7826 (CVE-2026-23631)
    severity: unknown
    title: Lua Use-After-Free may lead to remote code execution
    affected: ">= 7.0.0"
    fixedIn: TBD
    publishedAt: 2026-05-05
    url: https://github.com/redis/redis/security/advisories/GHSA-8ghh-qpmp-7826
  - id: GHSA-93m2-935m-8rj3 (CVE-2026-23479)
    severity: high
    title: Use-After-Free in unblock client flow may lead to remote code execution
    affected: ">= 7.2"
    fixedIn: TBD
    publishedAt: 2026-05-05
    url: https://github.com/redis/redis/security/advisories/GHSA-93m2-935m-8rj3
  - id: GHSA-jhjx-x4cf-4vm8 (CVE-2025-62507)
    severity: high
    title: Bug in XACKDEL may lead to stack overflow and potential RCE
    affected: ">= 8.2.0"
    fixedIn: 8.2.3
    publishedAt: 2025-11-02
    url: https://github.com/redis/redis/security/advisories/GHSA-jhjx-x4cf-4vm8
  - id: GHSA-4789-qfc9-5f9q (CVE-2025-49844)
    severity: critical
    title: Lua Use-After-Free may lead to remote code execution
    affected: All
    fixedIn: 6.2.20, 7.2.11, 7.4.6, 8.0.4, 8.2.2
    publishedAt: 2025-10-03
    url: https://github.com/redis/redis/security/advisories/GHSA-4789-qfc9-5f9q
  - id: GHSA-m8fj-85cg-7vhp (CVE-2025-46817)
    severity: high
    title: Lua library commands may lead to integer overflow and potential RCE
    affected: All
    fixedIn: TBD
    publishedAt: 2025-10-03
    url: https://github.com/redis/redis/security/advisories/GHSA-m8fj-85cg-7vhp
  - id: GHSA-4c68-q8q8-3g4f (CVE-2025-46819)
    severity: unknown
    title: Out of bound read due to a bug in LUA
    affected: All
    fixedIn: TBD
    publishedAt: 2025-10-03
    url: https://github.com/redis/redis/security/advisories/GHSA-4c68-q8q8-3g4f
  - id: GHSA-qrv7-wcrx-q5jp (CVE-2025-46818)
    severity: unknown
    title: Running Lua function as a different user
    affected: All
    fixedIn: TBD
    publishedAt: 2025-10-03
    url: https://github.com/redis/redis/security/advisories/GHSA-qrv7-wcrx-q5jp
  - id: GHSA-2r7g-8hpc-rpq9
    severity: high
    title: Multi-bulk commands sent by clients can lead to DoS
    affected: <= 8.0
    publishedAt: 2025-07-06
    url: https://github.com/redis/redis/security/advisories/GHSA-2r7g-8hpc-rpq9
  - id: GHSA-rp2m-q4j6-gr43 (CVE-2025-32023)
    severity: high
    title: Out of bounds write in hyperloglog commands leads to RCE
    affected: ">= 2.8"
    fixedIn: TBD
    publishedAt: 2025-07-06
    url: https://github.com/redis/redis/security/advisories/GHSA-rp2m-q4j6-gr43
---
