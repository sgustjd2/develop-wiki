---
checkedAt: 2026-12-23
latestVersion: v2.3.0
latestReleasedAt: 2025-02-27
versions:
  - version: v2.3.0
    releasedAt: 2025-02-27
    summary: .NET 8.0 이상을 지원하며 요청 변환 시 HttpRequestMessage.Content 속성 변경 시 예외가 발생한다.
    breaking: true
    url: https://github.com/dotnet/yarp/releases/tag/v2.3.0
  - version: v2.2.0
    releasedAt: 2024-09-03
    summary: .NET 6.0 및 8.0을 지원하며 WebSocket 관련 열거형 값과 API를 추가했다.
    breaking: true
    url: https://github.com/dotnet/yarp/releases/tag/v2.2.0
  - version: v2.1.0
    releasedAt: 2023-11-17
    summary: .NET 6.0, 7.0, 8.0를 지원하고 RequestTransformContext의 DestinationPrefix를 읽기/쓰기 가능하게 변경했다.
    breaking: true
    url: https://github.com/dotnet/yarp/releases/tag/v2.1.0
  - version: v2.0.1
    releasedAt: 2023-06-22
    summary: CVE-2023-33141 보안 취약점에 대한 수정 사항이 반영되었다.
    breaking: false
    url: https://github.com/dotnet/yarp/releases/tag/v2.0.1
  - version: v1.1.2
    releasedAt: 2023-06-22
    summary: YARP 1.1.1 이하 버전에서 발견된 보안 취약점 CVE-2023-33141에 대한 수정 사항이 반영되었다.
    breaking: false
    url: https://github.com/dotnet/yarp/releases/tag/v1.1.2
security:
  - id: GHSA-jrjw-qgr2-wfcg (CVE-2023-33141)
    severity: unknown
    title: Microsoft Security Advisory CVE-2023-33141 | YARP Denial of Service Vulnerability
    affected: <= 1.1.1, 2.0.0
    fixedIn: 1.1.2, 2.0.1
    publishedAt: 2023-06-22
    url: https://github.com/dotnet/yarp/security/advisories/GHSA-jrjw-qgr2-wfcg
  - id: GHSA-8xc6-g8xw-h2c4 (CVE-2022-26924)
    severity: high
    title: Microsoft Security Advisory CVE-2022-26924 | YARP Denial of Service Vulnerability
    affected: 1.0.0, 1.1.0-rc.1.22152.1
    fixedIn: 1.0.1, 1.1.0-rc.1.22211.2
    publishedAt: 2022-04-12
    url: https://github.com/dotnet/yarp/security/advisories/GHSA-8xc6-g8xw-h2c4
---
