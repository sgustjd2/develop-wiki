---
checkedAt: 2026-12-01
latestVersion: 0.27.38
latestReleasedAt: 2026-11-24
versions:
  - version: 0.27.38
    releasedAt: 2026-11-24
    summary: PDF 렌더링 성능을 개선하고 빈 CSV 파일 처리 및 다양한 데이터 파싱 오류를 수정했다.
    breaking: false
    url: https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38
  - version: 0.27.37
    releasedAt: 2026-11-06
    summary: PDF 추출 방식 개선, 좌표계 기본값 변경 및 다양한 파일 형식의 텍스트 추출 및 인코딩 오류를 수정했다.
    breaking: false
    url: https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.37
  - version: 0.27.36
    releasedAt: 2026-10-30
    summary: XML, PPTX, HTML 테이블, OCR, PDF, 파일 형식 감지 등 다양한 기능의 버그를 수정하고 일부 기본값을 변경했다.
    breaking: false
    url: https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.36
  - version: 0.27.35
    releasedAt: 2026-10-27
    summary: DOCX 단락 스타일 이름을 메타데이터에 노출하고 다양한 파일 형식의 파싱 오류를 수정했다.
    breaking: false
    url: https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.35
  - version: 0.27.34
    releasedAt: 2026-10-22
    summary: JSON 및 NDJSON 파티션 시 인코딩 설정을 준수하고 PPTX, 이메일, CSV, TSV 파일 읽기 관련 버그를 수정했다.
    breaking: false
    url: https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.34
security:
  - id: GHSA-v5mq-3xhg-98m9 (CVE-2026-104250)
    severity: unknown
    title: Stored XSS via unescaped HTML generation
    affected: <= 0.24.0
    fixedIn: 0.24.1
    publishedAt: 2026-07-27
    url: https://github.com/Unstructured-IO/unstructured/security/advisories/GHSA-v5mq-3xhg-98m9
  - id: GHSA-4mvj-m6j5-pmf7 (CVE-2026-71428)
    severity: critical
    title: Server-Side Request Forgery in unstructured URL-based partitioning
    affected: ">= 0.4.7, < 0.24.0"
    fixedIn: 0.24.0
    publishedAt: 2026-07-10
    url: https://github.com/Unstructured-IO/unstructured/security/advisories/GHSA-4mvj-m6j5-pmf7
  - id: GHSA-gm8q-m8mv-jj5m (CVE-2025-64712)
    severity: critical
    title: Path Traversal via Malicious MSG Attachment Allows Arbitrary File Write
    affected: <= 0.18.17
    fixedIn: 0.18.18
    publishedAt: 2026-02-03
    url: https://github.com/Unstructured-IO/unstructured/security/advisories/GHSA-gm8q-m8mv-jj5m
---
