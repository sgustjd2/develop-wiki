---
checkedAt: 2026-12-14
latestVersion: v1.9.13
latestReleasedAt: 2026-12-04
versions:
  - version: v1.9.13
    releasedAt: 2026-12-04
    summary: 센서 연결 시 JetStream 스트림과 K/V 저장소를 재생성하여 재시작 없이도 연결 오류를 해결했다.
    breaking: false
    url: https://github.com/argoproj/argo-events/releases/tag/v1.9.13
  - version: v1.9.12
    releasedAt: 2026-12-01
    summary: JetStream NATS 기본 이미지를 2.14.4로 업그레이드하고 보안 및 여러 버그를 수정했다.
    breaking: false
    url: https://github.com/argoproj/argo-events/releases/tag/v1.9.12
  - version: v1.9.11
    releasedAt: 2026-07-13
    summary: EventBus 상태 세트의 준비성 프로브와 GitHub App 인증 및 Kafka MSK IAM을 지원하며 로그 레벨 설정과 리더 선출 타임아웃 설정이 추가되었다.
    breaking: false
    url: https://github.com/argoproj/argo-events/releases/tag/v1.9.11
  - version: v1.9.10
    releasedAt: 2026-01-21
    summary: GitLab 그룹 웹훅의 EmojiEvents 지원과 이벤트 스트림 재시도 및 AMQP 정수 큐 인자 오류를 수정했다.
    breaking: false
    url: https://github.com/argoproj/argo-events/releases/tag/v1.9.10
  - version: v1.9.9
    releasedAt: 2025-12-03
    summary: Kafka 중복 의존성 허용, Lua 빈 배열 지원, Azure Service Bus 설정 추가 및 TimeFilter 시간대 지원 기능이 추가되었다.
    breaking: false
    url: https://github.com/argoproj/argo-events/releases/tag/v1.9.9
security:
  - id: GHSA-hmp7-x699-cvhq (CVE-2025-32445)
    severity: critical
    title: "Users can gain privileged access to the host system and cluster with EventSource and Sensor CR "
    affected: "< v1.9.6 "
    fixedIn: v1.9.6
    publishedAt: 2025-04-13
    url: https://github.com/argoproj/argo-events/security/advisories/GHSA-hmp7-x699-cvhq
  - id: GHSA-5q86-62xr-3r57 (CVE-2022-31054)
    severity: high
    title: Uses of deprecated API can be used to cause DoS in user-facing endpoints
    affected: < v1.7.1
    fixedIn: v1.7.1
    publishedAt: 2022-06-13
    url: https://github.com/argoproj/argo-events/security/advisories/GHSA-5q86-62xr-3r57
  - id: GHSA-qpgx-64h2-gc3c (CVE-2022-25856)
    severity: high
    title: Insecure path traversal in Git Trigger Source can lead to arbitrary file read
    affected: < v1.7.1
    fixedIn: v1.7.1
    publishedAt: 2022-06-13
    url: https://github.com/argoproj/argo-events/security/advisories/GHSA-qpgx-64h2-gc3c
---
