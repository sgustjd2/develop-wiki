---
checkedAt: 2026-11-30
latestVersion: v2.154.0
latestReleasedAt: 2026-11-26
versions:
  - version: v2.154.0
    releasedAt: 2026-11-26
    summary: Pages와 Keynote 테이블의 숫자, 날짜, 체크박스 셀 읽기 기능이 추가되었다.
    breaking: false
    url: https://github.com/docling-project/docling/releases/tag/v2.154.0
  - version: v2.153.0
    releasedAt: 2026-11-25
    summary: PDF 글자 정규화 옵션 추가와 이메일, USPTO, MS Word 등 다양한 파일 형식의 파싱 버그를 수정했다.
    breaking: false
    url: https://github.com/docling-project/docling/releases/tag/v2.153.0
  - version: v2.152.0
    releasedAt: 2026-11-23
    summary: PDF 파싱 취소 기능과 서버 기본 파이프라인 선택 기능이 추가되었다.
    breaking: false
    url: https://github.com/docling-project/docling/releases/tag/v2.152.0
  - version: v2.151.1
    releasedAt: 2026-11-19
    summary: 다양한 파일 형식의 데이터 보존 및 처리 방식 개선과 여러 버그를 수정했다.
    breaking: false
    url: https://github.com/docling-project/docling/releases/tag/v2.151.1
  - version: v2.151.0
    releasedAt: 2026-11-19
    summary: PPTX 차트 및 XLSX 이미지 읽기 기능이 추가되고 HTML 및 캘린더 관련 오류를 수정했다.
    breaking: false
    url: https://github.com/docling-project/docling/releases/tag/v2.151.0
security:
  - id: GHSA-73f3-fm24-hwwp
    severity: high
    title: docling CLI loads a .env file from the working directory or a parent directory, so an untrusted folder can run a program or redirect convert-remote
    affected: ">= 2.103.0, < 2.154.0"
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-73f3-fm24-hwwp
  - id: GHSA-ph55-ff4r-394x
    severity: unknown
    title: METS-GBS input reads tar extended-header data without a limit, so a small archive can exhaust memory
    affected: ">= 2.45.0, < 2.154.0"
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-ph55-ff4r-394x
  - id: GHSA-5vv3-8qw3-vx9m
    severity: unknown
    title: PPTX backend looks up each table cell with an XPath query over the whole table, so a small file can exhaust CPU
    affected: < 2.154.0
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-5vv3-8qw3-vx9m
  - id: GHSA-j6r9-346p-3jwx
    severity: unknown
    title: EPUB, PPTX and XLSX backends process one archive member once per reference, so a small file can exhaust memory and CPU
    affected: < 2.154.0
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-j6r9-346p-3jwx
  - id: GHSA-22fq-rcgj-7r62
    severity: unknown
    title: iWork backends limit Snappy decompression per member, not per document, so a small file can exhaust memory
    affected: ">= 2.121.0, < 2.154.0"
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-22fq-rcgj-7r62
  - id: GHSA-hf4h-9fqx-vxqc
    severity: unknown
    title: Generic ZIP input decompresses members without a default size limit, so a small archive can exhaust memory
    affected: ">= 2.143.0, < 2.154.0"
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-hf4h-9fqx-vxqc
  - id: GHSA-93mg-6p66-56j5
    severity: unknown
    title: LaTeX backend expands user-defined macros without a limit, so a small .tex file can exhaust memory and CPU
    affected: ">= 2.73.0, < 2.154.0"
    fixedIn: 2.154.0
    publishedAt: 2026-11-26
    url: https://github.com/docling-project/docling/security/advisories/GHSA-93mg-6p66-56j5
  - id: GHSA-39r3-7827-8r2r
    severity: unknown
    title: XLSX and AsciiDoc backends size table work by declared ranges and spans, so a small file can exhaust memory
    affected: ">= 2.6.0, < 2.151.1"
    fixedIn: 2.151.1
    publishedAt: 2026-11-19
    url: https://github.com/docling-project/docling/security/advisories/GHSA-39r3-7827-8r2r
  - id: GHSA-4gw8-58r9-7492
    severity: unknown
    title: USPTO patent XML backend joins text in quadratic time, so a small file can exhaust CPU
    affected: ">= 2.13.0, < 2.151.1"
    fixedIn: 2.151.1
    publishedAt: 2026-11-19
    url: https://github.com/docling-project/docling/security/advisories/GHSA-4gw8-58r9-7492
  - id: GHSA-g38r-q9hq-84mq
    severity: unknown
    title: METS-GBS backend resizes page images to the size declared in the OCR data without a pixel limit, so a small archive can exhaust memory
    affected: ">= 2.45.0, < 2.151.1"
    fixedIn: 2.151.1
    publishedAt: 2026-11-19
    url: https://github.com/docling-project/docling/security/advisories/GHSA-g38r-q9hq-84mq
---
