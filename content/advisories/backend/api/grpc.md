---
checkedAt: 2026-12-04
latestVersion: v1.86.0
latestReleasedAt: 2026-11-30
versions:
  - version: v1.86.0
    releasedAt: 2026-11-30
    summary: Core의 보안 업데이트와 Python의 GIL 데드락 및 컴파일러 패치 오류를 수정했다.
    breaking: false
    url: https://github.com/grpc/grpc/releases/tag/v1.86.0
  - version: v1.85.4
    releasedAt: 2026-11-20
    summary: 기능 개선 및 버그 수정을 포함한 업데이트가 진행되었다.
    breaking: false
    url: https://github.com/grpc/grpc/releases/tag/v1.85.4
  - version: v1.84.4
    releasedAt: 2026-11-20
    summary: gRPC Core 1.84.4 버전은 기능 개선 및 버그 수정을 포함한다.
    breaking: false
    url: https://github.com/grpc/grpc/releases/tag/v1.84.4
  - version: v1.85.3
    releasedAt: 2026-11-18
    summary: 채널을 닫을 때 Python 프로세스가 멈추는 데드락 버그를 수정했다.
    breaking: false
    url: https://github.com/grpc/grpc/releases/tag/v1.85.3
  - version: v1.85.2
    releasedAt: 2026-11-12
    summary: 기능 개선 및 버그 수정을 포함한 업데이트가 포함되었다.
    breaking: false
    url: https://github.com/grpc/grpc/releases/tag/v1.85.2
security:
  - id: GHSA-mp3j-8555-cjpj
    severity: high
    title: Remote Denial of Service (DoS) in gRPC-C++ Channelz v2 QueryTrace
    affected: <= 1.84.3 , 1.85.2
    fixedIn: 1.84.3, 1.85.2, 1.86.0
    publishedAt: 2026-11-24
    url: https://github.com/grpc/grpc/security/advisories/GHSA-mp3j-8555-cjpj
  - id: GHSA-rjr3-9pq9-5wm4
    severity: critical
    title: "gRPC C# (Grpc.Core): bundled CA store trusts compromised eMudhra intermediate CAs"
    affected: <= 2.46.6
    publishedAt: 2026-11-17
    url: https://github.com/grpc/grpc/security/advisories/GHSA-rjr3-9pq9-5wm4
  - id: GHSA-qmvf-qq7r-9572
    severity: unknown
    title: "gRPC Python (grpcio-health-checking): Denial of service in Health Watch RPC"
    affected: = 1.85.0
    fixedIn: 1.85.1
    publishedAt: 2026-11-05
    url: https://github.com/grpc/grpc/security/advisories/GHSA-qmvf-qq7r-9572
  - id: GHSA-7jmm-cgrp-9cvh
    severity: unknown
    title: "gRPC Python (grpcio): Memory leak in AsyncIO client-streaming calls with interceptors"
    affected: = 1.85.0
    fixedIn: 1.85.1
    publishedAt: 2026-11-05
    url: https://github.com/grpc/grpc/security/advisories/GHSA-7jmm-cgrp-9cvh
  - id: GHSA-v2cv-hgj4-927q
    severity: high
    title: xDS routing and RBAC disagree on host vs. :authority, allowing host-based RBAC bypass
    affected: ">= 1.44.0, < 1.85.1"
    fixedIn: 1.84.2 and 1.85.1
    publishedAt: 2026-11-04
    url: https://github.com/grpc/grpc/security/advisories/GHSA-v2cv-hgj4-927q
  - id: GHSA-mm89-g5jq-mmfq
    severity: critical
    title: "gRPC Objective-C (gRPC CocoaPod): bundled CA store trusts compromised eMudhra intermediate CAs"
    affected: ">= 1.84.0, < 1.84.1"
    fixedIn: 1.84.1
    publishedAt: 2026-10-28
    url: https://github.com/grpc/grpc/security/advisories/GHSA-mm89-g5jq-mmfq
  - id: GHSA-gvrc-7wf9-p7hg
    severity: critical
    title: "gRPC PHP (grpc/grpc Composer package): bundled CA store trusts compromised eMudhra intermediate CAs"
    affected: ">= 1.84.0, < 1.84.1"
    fixedIn: 1.84.1
    publishedAt: 2026-10-28
    url: https://github.com/grpc/grpc/security/advisories/GHSA-gvrc-7wf9-p7hg
  - id: GHSA-p3vr-xp4c-r8fh
    severity: critical
    title: "gRPC Ruby: bundled CA store trusts compromised eMudhra intermediate CAs"
    affected: ">= 1.84.0, < 1.84.1"
    fixedIn: 1.84.1
    publishedAt: 2026-10-28
    url: https://github.com/grpc/grpc/security/advisories/GHSA-p3vr-xp4c-r8fh
  - id: GHSA-2xm2-c8xx-p9vh
    severity: critical
    title: "gRPC Python (grpcio): bundled CA store trusts compromised eMudhra intermediate CAs"
    affected: ">= 1.84.0, < 1.84.1"
    fixedIn: 1.84.1
    publishedAt: 2026-10-27
    url: https://github.com/grpc/grpc/security/advisories/GHSA-2xm2-c8xx-p9vh
  - id: GHSA-hf3w-6hpw-qp67
    severity: high
    title: Multiple heap memory exhaustion (OOM) bug fixes in gRPC-C++
    affected: <= 1.83.0
    fixedIn: 1.83.1 and 1.82.2
    publishedAt: 2026-08-28
    url: https://github.com/grpc/grpc/security/advisories/GHSA-hf3w-6hpw-qp67
---
