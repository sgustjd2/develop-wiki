---
checkedAt: 2026-12-19
latestVersion: v6.2.1
latestReleasedAt: 2026-11-24
versions:
  - version: v6.2.1
    releasedAt: 2026-11-24
    summary: kube play 실행 시 실행 권한이 있는 ConfigMap과 Secret 오류 및 여러 기능적 버그를 수정하고 의존성 버전을 낮췄다.
    breaking: false
    url: https://github.com/podman-container-tools/podman/releases/tag/v6.2.1
  - version: v5.8.11
    releasedAt: 2026-11-24
    summary: 시크릿을 사용하는 읽기 전용 컨테이너와 루트리스 사용자의 oom_score_adj 설정 및 윈도우 VM 연결 오류를 수정했다.
    breaking: false
    url: https://github.com/podman-container-tools/podman/releases/tag/v5.8.11
  - version: v6.2.0
    releasedAt: 2026-11-10
    summary: 보안 취약점 해결과 함께 push 플랫폼 선택 및 kube play의 검증과 라벨 설정 기능이 추가되었다.
    breaking: false
    url: https://github.com/podman-container-tools/podman/releases/tag/v6.2.0
  - version: v5.8.10
    releasedAt: 2026-11-10
    summary: 이미지 레이블을 이용한 systemd 유닛 오작동과 이미지 검증 우회 및 seccomp 프로필 규칙 우회 보안 취약점을 해결했다.
    breaking: false
    url: https://github.com/podman-container-tools/podman/releases/tag/v5.8.10
  - version: v6.1.4
    releasedAt: 2026-10-12
    summary: WSL 3 환경에서 Podman이 작동하지 않던 문제를 수정하고 gvproxy와 Buildah 및 Storage 버전을 업데이트했다.
    breaking: false
    url: https://github.com/podman-container-tools/podman/releases/tag/v6.1.4
security:
  - id: GHSA-55rm-rwr7-q2wr (CVE-2026-121885)
    severity: unknown
    title: The `podman auto-update` may restart arbitrary systemd units based from the image labels
    affected: ">= v1.8.2, <v6.2.0"
    fixedIn: v6.2.0
    publishedAt: 2026-11-10
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-55rm-rwr7-q2wr
  - id: GHSA-2cvf-wqm6-wr9g (CVE-2026-94603)
    severity: critical
    title: The `podman run` command can be instructed to disable almost all sandboxing - including user-requested sandboxing - by image annotation
    affected: ">= v4.4.0"
    fixedIn: v5.8.8
    publishedAt: 2026-09-29
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-2cvf-wqm6-wr9g
  - id: GHSA-fx76-2j3w-2mx6 (CVE-2026-19730)
    severity: unknown
    title: podman quadlet install --replace does not fully replace the old file
    affected: ">= 5.7.0"
    fixedIn: v5.8.6
    publishedAt: 2026-08-13
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-fx76-2j3w-2mx6
  - id: GHSA-4hq8-gpf5-8p68 (CVE-2026-57231)
    severity: high
    title: Malformed Image can trick podman run into leaking host environment variables into the container
    affected: ">= v1.8.1, <= v5.8.3"
    fixedIn: v5.8.4
    publishedAt: 2026-06-24
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-4hq8-gpf5-8p68
  - id: GHSA-q6r4-3wmg-fwcq (CVE-2026-55686)
    severity: unknown
    title: WORKDIR symlink traversal vulnerability
    affected: ">= v3.0.0, <= v5.7.0"
    fixedIn: v5.7.1
    publishedAt: 2026-06-17
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-q6r4-3wmg-fwcq
  - id: GHSA-hc8w-h2mf-hp59 (CVE-2026-33414)
    severity: low
    title: PowerShell Command Injection in Podman HyperV Machine
    affected: ">= v4.8.0, <= v5.8.1"
    fixedIn: v5.8.2
    publishedAt: 2026-04-14
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-hc8w-h2mf-hp59
  - id: GHSA-wp3j-xq48-xpjw (CVE-2025-9566)
    severity: high
    title: podman kube play symlink traversal vulnerability
    affected: v4.0.0 to v5.6.0
    fixedIn: v5.6.1
    publishedAt: 2025-09-04
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-wp3j-xq48-xpjw
  - id: GHSA-65gg-3w2w-hr4h (CVE-2025-6032)
    severity: high
    title: podman machine missing TLS verification
    affected: v4.8.0 to v5.5.1
    fixedIn: v5.5.2
    publishedAt: 2025-06-24
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-65gg-3w2w-hr4h
  - id: GHSA-34xh-hvp7-r2j7
    severity: unknown
    title: Supply Chain vulnerability in containers/podman machine-os GitHub Actions workflow
    affected: none
    publishedAt: 2025-05-12
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-34xh-hvp7-r2j7
  - id: GHSA-874v-pj72-92f3 (CVE-2024-1753)
    severity: high
    title: "CVE-2024-1753 container escape at build time "
    affected: Podman v4.0->v4.9.3, and v5.0
    fixedIn: v4.9.4, v5.0.1.
    publishedAt: 2024-03-18
    url: https://github.com/podman-container-tools/podman/security/advisories/GHSA-874v-pj72-92f3
---
