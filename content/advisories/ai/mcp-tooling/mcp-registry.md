---
checkedAt: 2026-11-29
latestVersion: v1.8.21
latestReleasedAt: 2026-11-27
versions:
  - version: v1.8.21
    releasedAt: 2026-11-27
    summary: 발행 및 수정 시 서버 레코드와 중첩 문자열 크기 제한을 적용했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.21
  - version: v1.8.20
    releasedAt: 2026-11-27
    summary: 매칭 전 제네릭 OIDC 추가 클레임 유형을 검증하는 기능이 추가되었다.
    breaking: false
    url: https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.20
  - version: v1.8.19
    releasedAt: 2026-11-27
    summary: 패키지 게시 및 수정 시 패키지 소유권 확인 절차를 제한했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.19
  - version: v1.8.18
    releasedAt: 2026-11-27
    summary: 서버 편집 시 게시자 메타데이터 크기 제한을 적용했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.18
  - version: v1.8.17
    releasedAt: 2026-11-27
    summary: 사용자 작업용 스테이징 및 운영 환경의 워크로드 ID를 GKE ID로 전환하고 공유 자격 증명을 폐기했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.17
security:
  - id: GHSA-6whf-f7gm-x9cg
    severity: unknown
    title: GitHub Pages site control could grant publishing rights for an organization’s registry namespace
    affected: ">= 0.0.1, < 1.8.1"
    fixedIn: 1.8.1
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-6whf-f7gm-x9cg
  - id: GHSA-5wxh-cqfc-g442
    severity: low
    title: Registry writes could repeat package ownership checks within a single request
    affected: ">= 0.0.1, < 1.8.19"
    fixedIn: 1.8.19
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-5wxh-cqfc-g442
  - id: GHSA-63qw-32rh-g9jv
    severity: low
    title: Registry edits can exceed the 4 KiB publisher-metadata limit
    affected: ">= 1.2.0, < 1.8.18"
    fixedIn: 1.8.18
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-63qw-32rh-g9jv
  - id: GHSA-wqm4-g6j3-7272
    severity: unknown
    title: mcp-publisher login could leave credentials in the project directory
    affected: < 1.6.0
    fixedIn: 1.6.0
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-wqm4-g6j3-7272
  - id: GHSA-v3gx-9qjq-qw99
    severity: low
    title: Generic OIDC authentication could panic when comparing object-valued claims
    affected: ">= 0.0.1, < 1.8.20"
    fixedIn: 1.8.20
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-v3gx-9qjq-qw99
  - id: GHSA-gghq-332h-wjmj
    severity: low
    title: Oversized published records inflate catalog listing responses
    affected: ">= 0.0.1, < 1.8.21"
    fixedIn: 1.8.21
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gghq-332h-wjmj
  - id: GHSA-hmqx-f27x-7xgw
    severity: unknown
    title: A registry listing could block another publisher from listing the same remote endpoint
    affected: ">= 1.3.9, < 1.8.8"
    fixedIn: 1.8.8
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-hmqx-f27x-7xgw
  - id: GHSA-rxhc-fwc2-57jq
    severity: low
    title: Generic OIDC authentication can panic when matching list-valued claims
    affected: ">= 0.0.1, < 1.7.7"
    fixedIn: 1.7.7
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-rxhc-fwc2-57jq
  - id: GHSA-2v5f-5r6w-p67r (CVE-2026-45781)
    severity: low
    title: OCI validator skips ownership check on upstream rate limits
    affected: < 1.7.9
    fixedIn: ">= 1.7.9"
    publishedAt: 2026-05-12
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-2v5f-5r6w-p67r
  - id: GHSA-r48c-v28r-pf6v (CVE-2026-44430)
    severity: unknown
    title: "Unauthenticated SSRF: HTTP namespace verification dials 6to4 / NAT64 / site-local IPv6 addresses, bypassing private-address allowlist"
    affected: < 1.7.7
    fixedIn: ">= 1.7.7"
    publishedAt: 2026-05-04
    url: https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-r48c-v28r-pf6v
---
