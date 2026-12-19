---
title: CREATE INDEX CONCURRENTLY 실패 및 INVALID 인덱스
aka: []
category: performance
level: intermediate
summary: 실제 트래픽이 발생하는 테이블에 쓰기 차단 없이 인덱스를 생성하는 방법과 실패 시 발생하는 invalid 인덱스의 특징 및 해결
  방법을 다룹니다.
tags:
  - postgresql
  - index
  - concurrency
related: []
sources:
  - https://motitory.com/blog/postgresql-create-index-concurrently
updatedAt: 2026-12-20
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-20 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): CREATE INDEX CONCURRENTLY 실패·INVALID 인덱스 (PostgreSQL CREATE INDEX CONCURRENTLY failure and INVALID index)

## CREATE INDEX CONCURRENTLY의 특징

CREATE INDEX CONCURRENTLY는 쓰기 작업을 차단하지 않으며 SHARE UPDATE EXCLUSIVE 잠금을 사용한다. 따라서 ROW EXCLUSIVE 잠금과 충돌하지 않아 쓰기 작업이 계속될 수 있다. (facts:,) (근거 1, 2)

이 방식은 테이블을 두 번 스캔하며, 인덱스를 수정하거나 사용할 수 있는 모든 기존 트랜잭션이 완료될 때까지 기다려야 한다. 이로 인해 더 많은 작업과 CPU 및 I/O 부하가 발생하며 빌드 시간이 더 오래 걸린다. (facts:,) (근거 1, 3)

SHARE UPDATE EXCLUSIVE 잠금은 자기 자신과 충돌하므로, 한 테이블에는 한 번에 하나의 인덱스 빌드만 실행할 수 있다. (facts:) (근거 4)

CREATE INDEX CONCURRENTLY는 트랜잭션 블록 내부에서 실행할 수 없다. (facts:) (근거 8)

## 실패 시 발생하는 INVALID 인덱스

빌드 과정 중 데드락(deadlock)이나 유일성 위반(uniqueness violation)이 발생하여 명령이 실패하면 'invalid' 상태의 인덱스가 남게 된다. (facts:) (근거 5)

invalid 인덱스는 불완전할 수 있기 때문에 쿼리에서는 무시되지만, INSERT 및 관련 UPDATE 작업 시에는 유지 관리 비용(overhead)이 발생한다. (facts:) (근거 6)

## 복구 방법

실패한 인덱스를 복구하기 위해서는 해당 인덱스를 삭제(drop)하고 다시 CREATE INDEX CONCURRENTLY를 실행하거나, REINDEX INDEX CONCURRENTLY를 사용하는 방법이 있다. (facts:) (근거 7)

## 검토용 근거 (공개 전 삭제)

1. CREATE INDEX CONCURRENTLY는 쓰기 작업을 차단하지 않지만, 빌드 시간이 더 오래 걸리고 실패 시 정리할 대상이 남을 수 있습니다.
   - "Adding CONCURRENTLY is the usual way to build an index on a PostgreSQL table that is taking live traffic. It removes the write block, but the build takes longer, has to wait on other transactions, and can leave something behind to clean up if it fails." — https://motitory.com/blog/postgresql-create-index-concurrently
2. CREATE INDEX CONCURRENTLY는 SHARE UPDATE EXCLUSIVE 잠금을 사용하므로 쓰기 작업을 계속할 수 있습니다.
   - "CREATE INDEX CONCURRENTLY takes a SHARE UPDATE EXCLUSIVE lock instead. It does not conflict with ROW EXCLUSIVE , so writes keep going." — https://motitory.com/blog/postgresql-create-index-concurrently
3. 이 방식은 테이블을 두 번 스캔하며, 모든 기존 트랜잭션이 완료될 때까지 기다려야 하므로 더 많은 작업과 CPU 및 I/O 부하를 발생시킵니다.
   - "The table is scanned twice. The build waits for every existing transaction that could modify or use the index to finish. As a result it does more total work and takes significantly longer, and the extra CPU and I/O load can slow other operations." — https://motitory.com/blog/postgresql-create-index-concurrently
4. SHARE UPDATE EXCLUSIVE 잠금은 자기 자신과 충돌하므로, 한 테이블에는 한 번에 하나의 인덱스 빌드만 실행할 수 있습니다.
   - "SHARE UPDATE EXCLUSIVE conflicts with itself, which is why only one concurrent index build can run on a table at a time." — https://motitory.com/blog/postgresql-create-index-concurrently
5. 빌드 과정 중 데드락이나 유일성 위반이 발생하여 실패하면 'invalid' 상태의 인덱스가 남게 됩니다.
   - "If a problem such as a deadlock or a uniqueness violation occurs during a scan, the command fails but leaves an “invalid” index behind." — https://motitory.com/blog/postgresql-create-index-concurrently
6. invalid 인덱스는 쿼리에서는 무시되지만, INSERT 및 UPDATE 작업 시 유지 관리 비용(overhead)이 발생합니다.
   - "Queries ignore it because it may be incomplete, but INSERT and relevant UPDATE operations still have to maintain it, so it keeps adding update overhead." — https://motitory.com/blog/postgresql-create-index-concurrently
7. 실패한 인덱스를 복구하는 방법으로는 해당 인덱스를 삭제하고 다시 CREATE INDEX CONCURRENTLY를 실행하거나 REINDEX INDEX CONCURRENTLY를 사용하는 것이 있습니다.
   - "The documented recovery is to drop the index and run CREATE INDEX CONCURRENTLY again. Rebuilding it with REINDEX INDEX CONCURRENTLY is another option." — https://motitory.com/blog/postgresql-create-index-concurrently
8. CREATE INDEX CONCURRENTLY는 트랜잭션 블록 내부에서 실행할 수 없습니다.
   - "Not inside a transaction block. A plain CREATE INDEX can run inside BEGIN ... COMMIT ; CONCURRENTLY cannot." — https://motitory.com/blog/postgresql-create-index-concurrently
