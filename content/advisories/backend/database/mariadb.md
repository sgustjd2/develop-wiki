---
checkedAt: 2026-12-11
latestVersion: mariadb-13.1.2
latestReleasedAt: 2026-11-21
versions:
  - version: mariadb-13.1.2
    releasedAt: 2026-11-21
    summary: 제공된 릴리스 노트 내용이 비어 있어 요약할 수 없습니다.
    breaking: false
    url: https://github.com/MariaDB/server/releases/tag/mariadb-13.1.2
  - version: mariadb-12.3.4
    releasedAt: 2026-11-16
    summary: 제공된 릴리스 노트 내용이 없어 요약할 수 없습니다.
    breaking: false
    url: https://github.com/MariaDB/server/releases/tag/mariadb-12.3.4
  - version: mariadb-11.8.10
    releasedAt: 2026-11-16
    summary: 제공된 릴리스 노트 내용이 비어 있어 요약할 수 없습니다.
    breaking: false
    url: https://github.com/MariaDB/server/releases/tag/mariadb-11.8.10
  - version: mariadb-11.4.14
    releasedAt: 2026-11-16
    summary: 제공된 릴리스 노트 내용이 없어 요약할 수 없습니다.
    breaking: false
    url: https://github.com/MariaDB/server/releases/tag/mariadb-11.4.14
  - version: mariadb-10.11.20
    releasedAt: 2026-11-16
    summary: 제공된 릴리스 노트 내용이 없어 요약할 수 없습니다.
    breaking: false
    url: https://github.com/MariaDB/server/releases/tag/mariadb-10.11.20
security:
  - id: GHSA-cp3h-jjxp-9pvr
    severity: unknown
    title: Out-of-bound buffer read in ST_NumPoints() and ST_NumGeometries() of a truncated WKB
    affected: 10.6.1-10.6.25, 10.11.1-10.11.16, 11.4.1-11.4.10, 11.8.1-11.8.6, 12.3.1
    fixedIn: 10.6.26, 10.11.17, 11.4.11, 11.8.7, 12.3.2
    publishedAt: 2026-11-13
    url: https://github.com/MariaDB/server/security/advisories/GHSA-cp3h-jjxp-9pvr
  - id: GHSA-m5gf-432r-g5jw (CVE-2026-107814)
    severity: high
    title: Insecure $HOME in MariaDB rpm packages
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-21
    url: https://github.com/MariaDB/server/security/advisories/GHSA-m5gf-432r-g5jw
  - id: GHSA-89ph-64cf-gqcc (CVE-2026-107817)
    severity: unknown
    title: mysql_json plugin OOB reads
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-89ph-64cf-gqcc
  - id: GHSA-wfqg-88r5-55f6 (CVE-2026-107816)
    severity: unknown
    title: "`qc_info` plugin can do OOB reads if query contains \\0"
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-wfqg-88r5-55f6
  - id: GHSA-4wgx-ffg9-jrwq (CVE-2026-107815)
    severity: high
    title: One byte out-of-bound buffer write in DOS tables of the CONNECT engine
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-4wgx-ffg9-jrwq
  - id: GHSA-mhvc-vqcq-7vq5 (CVE-2026-107818)
    severity: high
    title: environment injection via wsrep bootstrap in the mariadb.service file
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-mhvc-vqcq-7vq5
  - id: GHSA-fmq9-qjxj-qpf7 (CVE-2026-107819)
    severity: unknown
    title: libmariadb allowed cleartext password leakage on TLS hostname verification failure
    affected: 3.4.1–3.4.9
    fixedIn: 3.4.10
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-fmq9-qjxj-qpf7
  - id: GHSA-c4gx-34mg-95q5 (CVE-2026-107821)
    severity: high
    title: insufficient validation of binary frm data when opening a table
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-c4gx-34mg-95q5
  - id: GHSA-2m85-2x26-36rf (CVE-2026-107822)
    severity: unknown
    title: database privilege escalation via user / role name collision in the acl cache
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-2m85-2x26-36rf
  - id: GHSA-g2q2-3936-cp37 (CVE-2026-107823)
    severity: high
    title: privilege escalation via incorrect view frm parsing
    affected: 10.6.1-10.6.27, 10.11.1-10.11.18, 11.4.1-11.4.12, 11.8.1-11.8.8, 12.3.1-12.3.2, 13.0.1
    fixedIn: 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, 13.0.2
    publishedAt: 2026-09-07
    url: https://github.com/MariaDB/server/security/advisories/GHSA-g2q2-3936-cp37
---
