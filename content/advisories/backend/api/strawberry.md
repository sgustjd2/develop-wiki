---
checkedAt: 2026-12-05
latestVersion: 0.345.0
latestReleasedAt: 2026-12-03
versions:
  - version: 0.345.0
    releasedAt: 2026-12-03
    summary: 개발 서버의 기본 호스트를 127.0.0.1로 변경하고 CORS 정책을 강화했다.
    breaking: false
    url: https://github.com/strawberry-graphql/strawberry/releases/tag/0.345.0
  - version: 0.344.0
    releasedAt: 2026-12-03
    summary: graphql-ws 프로토콜의 연결 초기화 및 타임아웃 문제를 수정하고 비동기 방식의 WebSocket 오리진 체크 오류를 해결했다.
    breaking: true
    url: https://github.com/strawberry-graphql/strawberry/releases/tag/0.344.0
  - version: 0.343.3
    releasedAt: 2026-12-01
    summary: 문서 내 반복되는 프래그먼트의 검증 및 실행 속도를 개선하고 리스트 연결의 처리 효율을 높였다.
    breaking: false
    url: https://github.com/strawberry-graphql/strawberry/releases/tag/0.343.3
  - version: 0.343.2
    releasedAt: 2026-12-01
    summary: ListConnection의 pagination 관련 버그를 수정하고 before 인자 사용 시 제약 사항을 개선했다.
    breaking: false
    url: https://github.com/strawberry-graphql/strawberry/releases/tag/0.343.2
  - version: 0.343.1
    releasedAt: 2026-12-01
    summary: "last: 0 쿼리 시 모든 항목을 반환하던 오류를 수정하고 사양에 맞게 변경했다."
    breaking: false
    url: https://github.com/strawberry-graphql/strawberry/releases/tag/0.343.1
security:
  - id: GHSA-x488-pr4w-4385
    severity: unknown
    title: Legacy graphql-ws never times out connections that don't send connection_init
    affected: < 0.344.0
    fixedIn: 0.344.0
    publishedAt: 2026-12-03
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-x488-pr4w-4385
  - id: GHSA-64r4-842v-74wr
    severity: high
    title: Async is_websocket_origin_allowed override accepts every WebSocket origin
    affected: ">= 0.339.0, < 0.344.0"
    fixedIn: 0.344.0
    publishedAt: 2026-12-03
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-64r4-842v-74wr
  - id: GHSA-wpfc-p7v6-r859
    severity: high
    title: Repeated connection_init on legacy graphql-ws swaps connection params under running operations and multiplies keep-alive tasks
    affected: < 0.344.0
    fixedIn: 0.344.0
    publishedAt: 2026-12-03
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-wpfc-p7v6-r859
  - id: GHSA-2jqm-fj24-8r24
    severity: unknown
    title: Overridden and inherited fields can be published without their permission classes
    affected: < 0.343.0
    fixedIn: 0.343.0
    publishedAt: 2026-12-01
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-2jqm-fj24-8r24
  - id: GHSA-354v-2m7p-9q7m
    severity: high
    title: Exponential time in info.selected_fields and relay.ListConnection with repeated fragment spreads
    affected: ">= 0.77.6, < 0.343.3"
    fixedIn: 0.343.3
    publishedAt: 2026-12-01
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-354v-2m7p-9q7m
  - id: GHSA-9gvj-vrvj-vjwh
    severity: high
    title: Exponential validation time in QueryDepthLimiter and MaxAliasesLimiter with repeated fragment spreads
    affected: ">= 0.78.0, < 0.343.3"
    fixedIn: 0.343.3
    publishedAt: 2026-12-01
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-9gvj-vrvj-vjwh
  - id: GHSA-6qmf-pw9w-hgj4
    severity: low
    title: "relay_max_results bypass in relay ListConnection via a before cursor or last: 0"
    affected: ">= 0.182.0, < 0.343.2"
    fixedIn: 0.343.2
    publishedAt: 2026-12-01
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-6qmf-pw9w-hgj4
  - id: GHSA-xh55-3p42-7v2h
    severity: unknown
    title: Permission classes returning a non-boolean value, such as an async generator, can grant access
    affected: < 0.338.0
    fixedIn: 0.338.0
    publishedAt: 2026-10-26
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-xh55-3p42-7v2h
  - id: GHSA-m952-2w3f-6r8h (CVE-2026-107727)
    severity: low
    title: Strawberry legacy graphql-ws retains naturally completed subscription slots
    affected: ">= 0.312.3, < 0.327.2"
    fixedIn: 0.327.2
    publishedAt: 2026-09-03
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-m952-2w3f-6r8h
  - id: GHSA-pfvf-fwfp-25mp (CVE-2026-107728)
    severity: high
    title: Synchronous permission checks can treat an awaitable authorization result as truthy
    affected: ">= 0.217.0, <= 0.326.0"
    fixedIn: 0.326.1
    publishedAt: 2026-08-31
    url: https://github.com/strawberry-graphql/strawberry/security/advisories/GHSA-pfvf-fwfp-25mp
---
