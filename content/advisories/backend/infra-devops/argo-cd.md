---
checkedAt: 2026-12-13
latestVersion: v3.6.6
latestReleasedAt: 2026-12-10
versions:
  - version: v3.6.6
    releasedAt: 2026-12-10
    summary: Helm 보안 업데이트로 values.schema.json 내 외부 $ref 참조가 금지되었다.
    breaking: false
    url: https://github.com/argoproj/argo-cd/releases/tag/v3.6.6
  - version: v3.5.12
    releasedAt: 2026-12-09
    summary: ApplicationSet의 음수 maxUpdate 오류와 캐시 갱신 관련 버그를 수정했다.
    breaking: false
    url: https://github.com/argoproj/argo-cd/releases/tag/v3.5.12
  - version: v3.4.18
    releasedAt: 2026-12-09
    summary: ApplicationSet의 음수 maxUpdate 오류와 컨트롤러의 동기화 상태 관련 버그를 수정했다.
    breaking: false
    url: https://github.com/argoproj/argo-cd/releases/tag/v3.4.18
  - version: v3.6.4
    releasedAt: 2026-12-02
    summary: 리소스 선택자에 의해 필터링된 대상 리소스를 제외하도록 수정하고 CLI 임시 디렉토리 정리 및 Dex 컨테이너 실행 방식 등을 개선했다.
    breaking: true
    url: https://github.com/argoproj/argo-cd/releases/tag/v3.6.4
  - version: v3.5.10
    releasedAt: 2026-12-01
    summary: Dex 컨테이너 실행 방식과 JWT 처리 및 UI 필터링 등 여러 버그를 수정했다.
    breaking: false
    url: https://github.com/argoproj/argo-cd/releases/tag/v3.5.10
security:
  - id: GHSA-v2hj-322q-6cg4
    severity: unknown
    title: Helm release name is evaluated as a template, disclosing repo-server environment variables
    affected: ">= 1.5.0, < 2.0.0"
    publishedAt: 2026-11-24
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-v2hj-322q-6cg4
  - id: GHSA-w7rw-fg89-2cjf
    severity: high
    title: A single unauthenticated request crashes the API server
    affected: ">= 0.5.0, < 2.0.0"
    publishedAt: 2026-11-24
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-w7rw-fg89-2cjf
  - id: GHSA-rxm8-qc6h-3c8h
    severity: high
    title: Helm chart home link allows stored XSS in the application details view
    affected: ">= 2.8.0"
    publishedAt: 2026-11-24
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-rxm8-qc6h-3c8h
  - id: GHSA-mfgm-4p7x-3ccr
    severity: high
    title: Repository create with upsert overwrites existing repositories without the update permission
    affected: ">= 2.14.0"
    publishedAt: 2026-11-24
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-mfgm-4p7x-3ccr
  - id: GHSA-jj8j-82j2-7ph7
    severity: unknown
    title: Secret masking is skipped when last-applied-configuration is not valid JSON (incomplete fix for CVE-2026-45737)
    affected: ">= 3.2.12, < 3.3.0 || >= 3.3.10, < 3.3.14 || >= 3.4.2, < 3.4.7 || = 3.5.0"
    fixedIn: 3.3.14, 3.4.7, 3.5.1, 3.6.0
    publishedAt: 2026-11-20
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-jj8j-82j2-7ph7
  - id: GHSA-fw5c-w8rc-j7fx (CVE-2026-113709)
    severity: critical
    title: A Kustomize Helm config home can run commands in the repo-server
    affected: ">= 2.1.0"
    publishedAt: 2026-10-07
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-fw5c-w8rc-j7fx
  - id: GHSA-9v9p-x54c-58gc (CVE-2026-113708)
    severity: critical
    title: A Kustomize remote ref can run commands in the repo-server
    affected: ">= 2.7.0"
    publishedAt: 2026-10-07
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-9v9p-x54c-58gc
  - id: GHSA-m3vr-7329-44ww (CVE-2026-113672)
    severity: critical
    title: A Jsonnet import can read files from the repo-server
    affected: ">= 0.9.0, < 2.0.0"
    publishedAt: 2026-10-07
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-m3vr-7329-44ww
  - id: GHSA-fmxq-cgp8-87wp (CVE-2026-77459)
    severity: critical
    title: AppProject restrictions bypassed by PreDelete/PostDelete resource hooks
    affected: ">= 2.10.0"
    publishedAt: 2026-10-07
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-fmxq-cgp8-87wp
  - id: GHSA-w996-f2wq-x9c6
    severity: unknown
    title: An oversized OCI manifest can exhaust repo-server memory
    affected: ">= 3.1.0, < 3.3.15 || >= 3.4.0, < 3.4.10 || >= 3.5.0, < 3.5.4 || = 3.6.0-rc1"
    fixedIn: 3.3.15, 3.4.10, 3.5.4, 3.6.0-rc2
    publishedAt: 2026-10-07
    url: https://github.com/argoproj/argo-cd/security/advisories/GHSA-w996-f2wq-x9c6
---
