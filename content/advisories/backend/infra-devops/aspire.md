---
checkedAt: 2026-12-14
latestVersion: v17.0.1
latestReleasedAt: 2026-12-04
versions:
  - version: v17.0.1
    releasedAt: 2026-12-04
    summary: AppHost 업데이트 및 디버깅을 수정하고 대시보드 사용성과 컨테이너 및 PostgreSQL 통합을 개선했다.
    breaking: false
    url: https://github.com/microsoft/aspire/releases/tag/v17.0.1
  - version: v17.0.0
    releasedAt: 2026-11-18
    summary: 리소스 중심 대시보드와 Go AppHosts 프리뷰 및 .NET 프로젝트 호스팅 기능이 추가되었다.
    breaking: true
    url: https://github.com/microsoft/aspire/releases/tag/v17.0.0
  - version: v13.6.5
    releasedAt: 2026-11-10
    summary: 대시보드 인증 강화와 컨테이너 텔레메트리 노출 방지 및 CLI 빌드 작업 디렉토리 격리 기능을 적용했다.
    breaking: false
    url: https://github.com/microsoft/aspire/releases/tag/v13.6.5
  - version: v13.6.4
    releasedAt: 2026-10-24
    summary: 리소스 시작 신뢰성을 개선하고 TypeScript AppHost의 Azure 게시 오류를 수정했으며 Unix에서 CLI 진단 로그 권한을 강화했다.
    breaking: false
    url: https://github.com/microsoft/aspire/releases/tag/v13.6.4
  - version: v13.6.3
    releasedAt: 2026-10-23
    summary: 읽히지 않은 리소스 감시로 인해 업데이트와 작업이 중단되는 현상을 수정했다.
    breaking: false
    url: https://github.com/microsoft/aspire/releases/tag/v13.6.3
security:
  - id: GHSA-4g86-54fm-h9h8 (CVE-2026-118740)
    severity: critical
    title: Microsoft Security Advisory CVE-2026-118740 - Aspire Security Feature Bypass Vulnerability
    affected: < 13.6.5
    fixedIn: 13.6.5
    publishedAt: 2026-11-11
    url: https://github.com/microsoft/aspire/security/advisories/GHSA-4g86-54fm-h9h8
  - id: GHSA-q6jf-24jf-m3cg (CVE-2026-120792)
    severity: high
    title: Microsoft Security Advisory CVE-2026-120792 - Aspire Information Disclosure Vulnerability
    affected: ">= 13.2.0, < 13.6.5"
    fixedIn: 13.6.5
    publishedAt: 2026-11-10
    url: https://github.com/microsoft/aspire/security/advisories/GHSA-q6jf-24jf-m3cg
  - id: GHSA-m63f-xhvm-6mv5 (CVE-2026-120778)
    severity: high
    title: Microsoft Security Advisory CVE-2026-120778 - Aspire Elevation of Privilege Vulnerability
    affected: ">= 13.2.0, < 13.6.5"
    fixedIn: 13.6.5
    publishedAt: 2026-11-10
    url: https://github.com/microsoft/aspire/security/advisories/GHSA-m63f-xhvm-6mv5
  - id: GHSA-f7vh-h5g3-7jrh (CVE-2026-120006)
    severity: high
    title: Microsoft Security Advisory CVE-2026-120006 - Aspire Elevation of Privilege Vulnerability
    affected: < 13.6.5
    fixedIn: 13.6.5
    publishedAt: 2026-11-10
    url: https://github.com/microsoft/aspire/security/advisories/GHSA-f7vh-h5g3-7jrh
---
