---
checkedAt: 2026-12-15
latestVersion: v2.10.2
latestReleasedAt: 2026-12-10
versions:
  - version: v2.10.2
    releasedAt: 2026-12-10
    summary: 아티팩트 검증 강화 및 컨트롤러 버그 수정과 Helm 업데이트를 수행했다.
    breaking: false
    url: https://github.com/fluxcd/flux2/releases/tag/v2.10.2
  - version: v2.10.1
    releasedAt: 2026-11-20
    summary: 자격 증명 캐시 수정과 ORAS 업데이트 및 Git 체크아웃 관련 버그를 해결했다.
    breaking: false
    url: https://github.com/fluxcd/flux2/releases/tag/v2.10.1
  - version: v2.10.0
    releasedAt: 2026-10-26
    summary: 객체 ID 기능이 정식 출시되고 알림 API가 v1으로 승격되었으며 새로운 알림 제공자와 아티팩트 저장소 기능이 추가되었다.
    breaking: true
    url: https://github.com/fluxcd/flux2/releases/tag/v2.10.0
  - version: v2.9.6
    releasedAt: 2026-10-01
    summary: 업그레이드 시 CRD 재적용 방지 및 HelmRelease 상태 복구와 Azure Blob 재다운로드 방지 및 캐시 오류 수정 등을 수행했다.
    breaking: false
    url: https://github.com/fluxcd/flux2/releases/tag/v2.9.6
  - version: v2.9.5
    releasedAt: 2026-08-31
    summary: Helm과 Source 컨트롤러를 업스트림 버전으로 업데이트하고 kubeconfig 보안을 강화했으며 임시 디렉토리 삭제 및 치환 오류를 수정했다.
    breaking: false
    url: https://github.com/fluxcd/flux2/releases/tag/v2.9.5
security:
  - id: GHSA-mwcp-qpcg-fr7c
    severity: high
    title: Improper network isolation allows event spoofing, DoS and unauthorized status updates
    affected: < v2.9.3
    fixedIn: v2.9.4
    publishedAt: 2026-08-11
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-mwcp-qpcg-fr7c
  - id: GHSA-f4p5-x4vc-mh4v (CVE-2022-39272)
    severity: unknown
    title: Improper use of metav1.Duration allows for Denial of Service
    affected: < v0.35.0 >= v0.1.0
    fixedIn: v0.35.0
    publishedAt: 2022-10-19
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-f4p5-x4vc-mh4v
  - id: GHSA-p2g7-xwvr-rrw3 (CVE-2022-36049)
    severity: high
    title: Helm Controller denial of service
    affected: < v0.23.0 >= v0.0.4
    fixedIn: v0.23.0
    publishedAt: 2022-09-07
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-p2g7-xwvr-rrw3
  - id: GHSA-xwf3-6rgv-939r (CVE-2022-36035)
    severity: high
    title: Flux CLI Workload Injection
    affected: < v0.32.0 >= v0.21.0
    fixedIn: v0.32.0
    publishedAt: 2022-08-31
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-xwf3-6rgv-939r
  - id: GHSA-7pwf-jg34-hxwp (CVE-2022-24878)
    severity: high
    title: Improper path handling in Kustomization files allows for denial of service
    affected: < v0.24.0 >= v0.16.0
    fixedIn: v0.29.0
    publishedAt: 2022-05-04
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-7pwf-jg34-hxwp
  - id: GHSA-j77r-2fxf-5jrw (CVE-2022-24877)
    severity: critical
    title: Improper path handling in Kustomization files allows path traversal
    affected: < v0.24.0
    fixedIn: v0.24.0
    publishedAt: 2022-05-04
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-j77r-2fxf-5jrw
  - id: GHSA-vvmq-fwmg-2gjc (CVE-2022-24817)
    severity: critical
    title: Improper kubeconfig validation allows arbitrary code execution
    affected: < v0.29.0 >= v0.1.0
    fixedIn: v0.29.0
    publishedAt: 2022-05-04
    url: https://github.com/fluxcd/flux2/security/advisories/GHSA-vvmq-fwmg-2gjc
---
