---
checkedAt: 2026-12-16
latestVersion: v2.339.0
latestReleasedAt: 2026-12-10
versions:
  - version: v2.339.0
    releasedAt: 2026-12-10
    summary: Docker와 dotnet SDK를 업데이트하고 GitHub 컨텍스트 상속 및 파일 경로 오류를 수정했다.
    breaking: false
    url: https://github.com/actions/runner/releases/tag/v2.339.0
  - version: v2.338.2
    releasedAt: 2026-10-26
    summary: Docker와 Buildx 및 dotnet SDK를 최신 버전으로 업데이트하고 Node.js 20 지원 종료일을 2026년 9월 23일로 변경했다.
    breaking: false
    url: https://github.com/actions/runner/releases/tag/v2.338.2
  - version: v2.338.0
    releasedAt: 2026-10-06
    summary: Docker와 Buildx 및 dotnet SDK를 최신 버전으로 업데이트하고 Node.js 20 지원 종료일을 2026년 9월 23일로 변경했다.
    breaking: false
    url: https://github.com/actions/runner/releases/tag/v2.338.0
  - version: v2.337.0
    releasedAt: 2026-08-26
    summary: 닷넷 SDK와 Node 및 Docker 버전을 업데이트하고 디버거 메시지 마스킹 및 웹소켓 예외 오류를 수정했다.
    breaking: false
    url: https://github.com/actions/runner/releases/tag/v2.337.0
  - version: v2.336.0
    releasedAt: 2026-07-20
    summary: 셀프 저장소 액션 참조 구문 추가와 $GITHUB_ARTIFACTS 환경 파일 지원 및 캐시 모드 노출 기능이 추가되었다.
    breaking: false
    url: https://github.com/actions/runner/releases/tag/v2.336.0
security:
  - id: GHSA-2c6m-6gqh-6qg3 (CVE-2022-39321)
    severity: unknown
    title: Docker Command Escaping in the GitHub Actions Runner
    affected: < 2.296.1
    fixedIn: 2.296.2, 2.293.1, 2.289.4, 2.285.2, 2.283.4
    publishedAt: 2022-10-24
    url: https://github.com/actions/runner/security/advisories/GHSA-2c6m-6gqh-6qg3
---
