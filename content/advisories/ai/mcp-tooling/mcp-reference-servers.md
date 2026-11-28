---
checkedAt: 2026-11-29
latestVersion: v2.6.0
latestReleasedAt: 2026-11-27
versions:
  - version: v2.6.0
    releasedAt: 2026-11-27
    summary: 세 개 서버의 보안 취약점 8건을 수정하고 관련 패키지 버전을 업데이트했다.
    breaking: true
    url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.6.0
  - version: v2.5.0
    releasedAt: 2026-11-18
    summary: 세 개 서버의 보안 취약점 8건을 수정하고 관련 패키지 버전을 업데이트했다.
    breaking: true
    url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.5.0
  - version: v2.4.0
    releasedAt: 2026-11-11
    summary: 세 개 서버의 보안 취약점 6건을 수정하고 관련 패키지 버전을 업데이트했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.4.0
  - version: v2.3.0
    releasedAt: 2026-11-04
    summary: everything 패키지에 리소스 컬렉션 예시 추가와 아이콘 테마 적용 및 버그를 수정했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.3.0
  - version: v2.2.0
    releasedAt: 2026-10-28
    summary: 보안 취약점 해결을 위해 Node.js 런타임과 Python certifi 패키지를 업데이트했다.
    breaking: false
    url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.2.0
security:
  - id: GHSA-48j5-hj63-c82c
    severity: unknown
    title: Memory saveGraph temp-path race exposes protected files through symlinked chmod
    affected: ">= 1.0.0, < 2.2.2"
    fixedIn: 2.2.2
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c
  - id: GHSA-qf89-h82f-h5r5
    severity: low
    title: Git merge overwrites ignored local files despite no-overwrite-ignore
    affected: ">= 2026.11.4, < 2026.11.27"
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5
  - id: GHSA-5pwg-5xfw-x322
    severity: unknown
    title: "mcp-server-git: git_show can read outside --repository after a concurrent alternates rewrite"
    affected: < 2026.11.27
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322
  - id: GHSA-3whj-m8jj-x97q
    severity: unknown
    title: Configured Git repository root can be retargeted through a .git pointer
    affected: < 2026.11.27
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q
  - id: GHSA-6663-fm5v-gqm5
    severity: high
    title: mcp-server-git runs programs named by a repository's own .git/config through the Git LFS filter
    affected: < 2026.11.27
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5
  - id: GHSA-g7v6-hfx3-8rv6
    severity: low
    title: "Incomplete fix for GHSA-3rxj-6jhw-qfv7: robots.txt path normalisation in mcp-server-fetch still misses backslash and path-parameter spellings"
    affected: ">= 2026.10.10, < 2026.11.27"
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-g7v6-hfx3-8rv6
  - id: GHSA-wvv2-676g-r57j
    severity: unknown
    title: "mcp-server-git: git_remote credential redaction bypass via TAB in remote name or prefixed URL exposes host git credentials"
    affected: ">= 2026.11.4, < 2026.11.27"
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j
  - id: GHSA-f33v-89w7-f9vc
    severity: unknown
    title: "mcp-server-git: `repo_path` expands environment variables and the error message discloses their values"
    affected: < 2026.11.27
    fixedIn: 2026.11.27
    publishedAt: 2026-11-27
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc
  - id: GHSA-rq2p-q7c4-6g27
    severity: low
    title: Symlink swap after validation lets the directory-listing tools return entry names from outside allowedDirectories
    affected: < 2.4.0
    fixedIn: 2.4.0
    publishedAt: 2026-11-18
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rq2p-q7c4-6g27
  - id: GHSA-h2g3-rwxm-xfm3
    severity: high
    title: "mcp-server-git 2026.11.11: git_merge runs gc.recentObjectsHook from the repository's own config"
    affected: ">= 2026.11.4, < 2026.11.18"
    fixedIn: 2026.11.18
    publishedAt: 2026-11-18
    url: https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-h2g3-rwxm-xfm3
---
