---
checkedAt: 2026-12-16
latestVersion: v4.3.3
latestReleasedAt: 2026-12-06
versions:
  - version: v4.3.3
    releasedAt: 2026-12-06
    summary: 보안 취약점 해결을 위한 보안 릴리스이므로 업데이트를 권장한다.
    breaking: false
    url: https://github.com/helm/helm/releases/tag/v4.3.3
  - version: v3.22.2
    releasedAt: 2026-12-06
    summary: 보안 취약점 해결을 위한 보안 릴리스이므로 업그레이드를 권장한다.
    breaking: false
    url: https://github.com/helm/helm/releases/tag/v3.22.2
  - version: v4.3.2
    releasedAt: 2026-11-13
    summary: 명령어 도움말 텍스트를 수정하고 레지스트리에서 항상 구성 가능한 트랜스포트를 반환하도록 수정했다.
    breaking: false
    url: https://github.com/helm/helm/releases/tag/v4.3.2
  - version: v4.3.1
    releasedAt: 2026-10-15
    summary: HookOnlyStrategy에서 CRD 생성을 기다리도록 수정하고 golangci-lint 버전을 v2.14.0으로 업데이트했다.
    breaking: false
    url: https://github.com/helm/helm/releases/tag/v4.3.1
  - version: v3.22.1
    releasedAt: 2026-10-15
    summary: Go 패키지 취약점 제거를 위해 의존성을 업데이트하고 k8s.io Go 패키지를 갱신했다.
    breaking: false
    url: https://github.com/helm/helm/releases/tag/v3.22.1
security:
  - id: GHSA-h9jf-x595-f46h
    severity: unknown
    title: Memory exhaustion from deeply nested or wide subchart archives during chart loading
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-07
    url: https://github.com/helm/helm/security/advisories/GHSA-h9jf-x595-f46h
  - id: GHSA-qjw6-785x-f32h
    severity: unknown
    title: OCI registry credentials supplied on the command line are sent to every registry a chart names
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-06
    url: https://github.com/helm/helm/security/advisories/GHSA-qjw6-785x-f32h
  - id: GHSA-57p9-mwjh-ccg7
    severity: unknown
    title: Uncapped chart archive entry count allows memory-exhaustion DoS
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-06
    url: https://github.com/helm/helm/security/advisories/GHSA-57p9-mwjh-ccg7
  - id: GHSA-7jrj-346p-74mh
    severity: high
    title: Chart content cache accepts an unverified repository-supplied digest as its key
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-06
    url: https://github.com/helm/helm/security/advisories/GHSA-7jrj-346p-74mh
  - id: GHSA-93vf-7wpc-3qjq
    severity: unknown
    title: Memory exhaustion and limited blind SSRF via schema `$ref` resolution
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-06
    url: https://github.com/helm/helm/security/advisories/GHSA-93vf-7wpc-3qjq
  - id: GHSA-2hw7-vh8c-mm54
    severity: unknown
    title: Unbounded repository response read allows memory-exhaustion denial of service
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-06
    url: https://github.com/helm/helm/security/advisories/GHSA-2hw7-vh8c-mm54
  - id: GHSA-pc4m-vgvp-h97q
    severity: unknown
    title: Bypassed provenance verification when building Helm dependencies
    affected: ">= 4.0.0, <= 4.3.2"
    fixedIn: 4.3.3
    publishedAt: 2026-12-06
    url: https://github.com/helm/helm/security/advisories/GHSA-pc4m-vgvp-h97q
  - id: GHSA-vmx8-mqv2-9gmg (CVE-2026-35204)
    severity: high
    title: Path traversal in plugin metadata version enables arbitrary file write outside Helm plugin directory
    affected: ">=4.0.0,<=4.1.3"
    fixedIn: 4.1.4
    publishedAt: 2026-04-09
    url: https://github.com/helm/helm/security/advisories/GHSA-vmx8-mqv2-9gmg
  - id: GHSA-q5jf-9vfq-h4h7 (CVE-2026-35205)
    severity: critical
    title: Plugin verification fails open when `.prov` is missing, allowing unsigned plugin install
    affected: ">=4.0.0,<=4.1.3"
    fixedIn: 4.1.4
    publishedAt: 2026-04-09
    url: https://github.com/helm/helm/security/advisories/GHSA-q5jf-9vfq-h4h7
  - id: GHSA-hr2v-4r36-88hr (CVE-2026-35206)
    severity: unknown
    title: Helm Chart extraction output directory collapse via `Chart.yaml` name dot-segment
    affected: <=3.20.1,<=4.1.3
    fixedIn: 3.20.2,4.1.4
    publishedAt: 2026-04-09
    url: https://github.com/helm/helm/security/advisories/GHSA-hr2v-4r36-88hr
---
