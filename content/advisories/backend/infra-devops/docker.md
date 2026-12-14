---
checkedAt: 2026-12-15
latestVersion: docker-v29.10.2
latestReleasedAt: 2026-12-10
versions:
  - version: docker-v29.10.2
    releasedAt: 2026-12-10
    summary: 양자 내성 TLS 키 교환을 기본으로 활성화하고 보안 취약점 및 CPU 과다 사용 문제를 수정했다.
    breaking: false
    url: https://github.com/moby/moby/releases/tag/docker-v29.10.2
  - version: client/v0.6.4
    releasedAt: 2026-12-10
    summary: HTTP 연결 업그레이드 실패 시 오류 보고를 수정하고 Go 최소 버전을 1.25로 업데이트했다.
    breaking: false
    url: https://github.com/moby/moby/releases/tag/client/v0.6.4
  - version: api/v1.57.1
    releasedAt: 2026-12-10
    summary: 서비스 업데이트 상태에 롤백 상태를 추가하고 API 문서의 예시를 수정했다.
    breaking: false
    url: https://github.com/moby/moby/releases/tag/api/v1.57.1
  - version: docker-v29.10.1
    releasedAt: 2026-11-24
    summary: 보안 취약점 수정과 이미지 빌드 오류 및 AppArmor 프로필 관련 버그를 해결했다.
    breaking: false
    url: https://github.com/moby/moby/releases/tag/docker-v29.10.1
  - version: docker-v29.10.0
    releasedAt: 2026-11-16
    summary: 루프백 주소가 더 이상 보안되지 않은 레지스트리로 자동 취급되지 않아 설정 변경이 필요하다.
    breaking: true
    url: https://github.com/moby/moby/releases/tag/docker-v29.10.0
security:
  - id: GHSA-vfmq-r373-x89f (CVE-2026-135124)
    severity: unknown
    title: Race in docker cp lets a container write through read-only bind mounts
    affected: " < 29.10.1"
    fixedIn: 29.10.1
    publishedAt: 2026-11-24
    url: https://github.com/moby/moby/security/advisories/GHSA-vfmq-r373-x89f
  - id: GHSA-6jhp-7446-hf7f (CVE-2026-115538)
    severity: high
    title: iptables rules for overlay-network encryption are not reinstalled after a firewalld reload
    affected: < 29.9.3
    fixedIn: 29.9.3
    publishedAt: 2026-11-10
    url: https://github.com/moby/moby/security/advisories/GHSA-6jhp-7446-hf7f
  - id: GHSA-7cfq-22r6-qp73 (CVE-2026-92543)
    severity: high
    title: Docker Engine insecure-registry fallback via malicious DNS responses
    affected: < v2.0.0-beta.25
    fixedIn: v2.0.0-beta.25
    publishedAt: 2026-10-01
    url: https://github.com/moby/moby/security/advisories/GHSA-7cfq-22r6-qp73
  - id: GHSA-6m9p-4h64-m6vh (CVE-2026-92542)
    severity: unknown
    title: Blind VXLAN injection into encrypted overlay networks from cluster peer
    affected: <= v2.0.0-beta.24
    fixedIn: v2.0.0-beta.25
    publishedAt: 2026-10-01
    url: https://github.com/moby/moby/security/advisories/GHSA-6m9p-4h64-m6vh
  - id: GHSA-rg2x-37c3-w2rh (CVE-2026-42306)
    severity: high
    title: Race condition in docker cp allows bind mount redirection to host path
    affected: < 29.5.1
    fixedIn: 29.5.1
    publishedAt: 2026-05-18
    url: https://github.com/moby/moby/security/advisories/GHSA-rg2x-37c3-w2rh
  - id: GHSA-vp62-88p7-qqf5 (CVE-2026-41568)
    severity: unknown
    title: Race condition in docker cp allows creation of arbitrary empty files on the host via symlink swap
    affected: < 29.5.1
    fixedIn: 29.5.1
    publishedAt: 2026-05-18
    url: https://github.com/moby/moby/security/advisories/GHSA-vp62-88p7-qqf5
  - id: GHSA-x86f-5xw2-fm2r (CVE-2026-41567)
    severity: high
    title: "`PUT /containers/{id}/archive` executes container binary on the host"
    affected: < v2.0.0-beta.14
    fixedIn: v2.0.0-beta.14
    publishedAt: 2026-05-18
    url: https://github.com/moby/moby/security/advisories/GHSA-x86f-5xw2-fm2r
  - id: GHSA-pxq6-2prw-chj9 (CVE-2026-33997)
    severity: unknown
    title: Off-by-one error in plugin privilege validation
    affected: < 29.3.1
    fixedIn: 29.3.1
    publishedAt: 2026-03-25
    url: https://github.com/moby/moby/security/advisories/GHSA-pxq6-2prw-chj9
  - id: GHSA-x744-4wpc-v9h2 (CVE-2026-34040)
    severity: high
    title: AuthZ plugin bypass with oversized request body
    affected: < 29.3.1
    fixedIn: 29.3.1
    publishedAt: 2026-03-25
    url: https://github.com/moby/moby/security/advisories/GHSA-x744-4wpc-v9h2
  - id: GHSA-x4rx-4gw3-53p4 (CVE-2025-54388)
    severity: unknown
    title: "Firewalld reload makes published container ports accessible from remote hosts "
    affected: 28.2.x, 28.3.0, 28.3.1, 28.3.2
    fixedIn: ">= 28.3.3"
    publishedAt: 2025-07-29
    url: https://github.com/moby/moby/security/advisories/GHSA-x4rx-4gw3-53p4
---
