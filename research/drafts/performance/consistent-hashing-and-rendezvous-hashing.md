---
title: 변경 시 연결 변동이 작은 서브세팅 (Consistent Hashing and Rendezvous Hashing)
aka: []
category: performance
level: intermediate
summary: 서버의 추가 또는 제거 시 데이터 재매핑을 최소화하기 위해 사용하며, 일관된 해싱과 랑데부 해싱이 대표적이다.
tags:
  - consistent-hashing
  - rendezvous-hashing
  - scalability
related: []
sources:
  - https://en.wikipedia.org/wiki/Consistent_hashing
  - https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
  - https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
  - https://bytebytego.com/guides/consistent-hashing/
updatedAt: 2026-11-29
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-11-29 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): 변경 시 연결 변동이 작은 서브세팅(rendezvous 등) (Consistent Hashing and Rendezvous Hashing)

## 해싱 방식의 문제점과 필요성

단순 모듈로 연산(modulo operation)을 사용하는 일반적인 해시 함수는 키와 슬롯 사이의 매핑을 정의하므로, 서버가 추가되거나 제거될 때 거의 모든 키를 재매핑해야 하는 문제가 발생한다. (근거 1, 10, 24)

클러스터 규모가 고정되어 있고 데이터 분포가 균등할 때는 단순 해싱 방식이 잘 작동하지만, 새로운 서버가 추가되거나 기존 서버가 제거되면 많은 데이터 이동과 캐시 미스(cache miss)를 유발한다. (근거 16, 17)

## Consistent Hashing (일관된 해싱)

Consistent Hashing은 키와 노드를 동일한 원형 해시 공간(ring)에 매핑한다. (근거 8, 25)

서버의 이름이나 IP 주소를 해시 함수로 해싱하여 링 위에 배치하며, 키와 노드를 동일한 식별자 공간에 매핑하기 위해 동일한 해시 함수를 사용해야 한다. (근거 13, 19)

특정 객체의 서버를 찾기 위해서는 링 위에서 객체 키의 위치부터 시계 방향으로 서버가 나올 때까지 이동한다. (근거 20)

새로운 노드가 추가되면 이전 노드로부터 해당 노드의 호(arc)에 해당하는 키만 소유하게 되며, 노드가 제거되면 해당 노드의 키는 다음 시계 방향의 후속 노드로 전송된다. (근거 11, 12, 21)

N개의 노드 중 하나를 추가하거나 제거하면 전체 키 중 약 1/N의 키만 이동한다. (근거 9, 15)

서버 장애 시 모든 BLOB이 다음 서버로 재할당되어 해당 서버의 부하가 두 배로 늘어날 수 있으나, 각 서버를 단위 원 위에 여러 위치에 해싱하여 BLOB을 더 고르게 재분배할 수 있다. (근거 5, 6)

가상 노드(virtual nodes)는 해시 원형 공간을 더 작은 하위 범위로 나누어 재균형 프로세스를 빠르게 하고, 결함 허용 및 이기종 서버 관리를 용이하게 한다. (근거 26)

Consistent Hashing은 서버의 추가 또는 제거 시 슬롯 수에 비례하는 양의 아이템만 재배치하면 되며, 서버가 임의의 순서로 추가되거나 제거되는 것을 허용한다. (근거 2, 3)

이 기술은 대규모 웹 애플리케이션에서 시스템 전체의 파급 효과 없이 견고한 캐싱을 제공하기 위해 사용되며, Amazon DynamoDB, Apache Cassandra, Akamai와 같은 사례에서 데이터 이동 최소화 및 콘텐츠 분산을 위해 사용된다. (근거 4, 22, 23)

각 클라이언트는 중앙 디렉토리 없이 독립적으로 키 배치를 계산할 수 있어 조정 오버헤드와 단일 장애점을 줄인다. (근거 14)

조회 시간 측면에서 Consistent Hashing은 일반적으로 O(log(NV))의 시간이 걸린다. (근거 30)

## Rendezvous Hashing (랑데부 해싱)

Rendezvous Hashing은 최고 무작위 가중치(HRW) 알고리즘을 사용하여 Consistent Hashing의 목표를 달성한다. (근거 7)

각 키에 대해 모든 가능한 서버의 순위를 계산하여 가장 높은 순위의 서버에 키를 할당한다. (근거 27)

서버가 추가되거나 제거될 때 해당 서버와 관련된 키들만 영향을 받는다. (근거 28)

키와 서버를 함께 해싱하여 정렬하는 방식으로 구현할 수 있어 Consistent Hashing보다 구현이 더 간단하다. (근거 29)

조회 시간 측면에서 Rendezvous Hashing은 일반적으로 O(N)의 시간이 소요된다. (근거 30)

## 검토용 근거 (공개 전 삭제)

1. 일반적인 해시 함수는 키와 슬롯 사이의 매핑이 모듈로 연산에 의해 정의되므로 거의 모든 키를 재매핑해야 한다.
   - "ses nearly all keys to be remapped because the mapping between the keys and the slots is defined by a modular operation ." — https://en.wikipedia.org/wiki/Consistent_hashing
2. 일관된 해싱은 서버의 추가 또는 제거 시 슬롯 수에 비례하는 양의 아이템만 재배치하면 된다.
   - "The addition of a server and the removal of a server (during scalability or outage) requires only n u m _ k e y s / n u m _ s l o t s items to be re-shuffled when the number of slots (i.e. servers) change." — https://en.wikipedia.org/wiki/Consistent_hashing
3. 일관된 해싱은 서버가 임의의 순서로 추가되거나 제거되는 것을 허용한다.
   - "while consistent hashing allows servers to be added and removed in an arbitrary order." — https://en.wikipedia.org/wiki/Consistent_hashing
4. 일관된 해싱은 서버 장애 시 발생하는 시스템 전체의 파급 효과 없이 견고한 캐싱을 제공하기 위해 사용된다.
   - "Consistent hashing has also been used to reduce the impact of partial system failures in large web applications to provide robust caching without incurring the system-wide fallout of a failure." — https://en.wikipedia.org/wiki/Consistent_hashing
5. 서버가 실패할 경우 모든 BLOB이 다음 서버로 재할당되어 해당 서버의 부하가 두 배로 늘어날 수 있다.
   - "In the basic scheme above, if a server fails, all its BLOBs are reassigned to the next server in clockwise order, potentially doubling the load of that server." — https://en.wikipedia.org/wiki/Consistent_hashing
6. 서버 실패 시 BLOB을 더 고르게 재분배하기 위해 각 서버를 단위 원 위에 여러 위치에 해싱할 수 있다.
   - "To ensure a more even redistribution of BLOBs on server failure, each server can be hashed to multiple locations on the unit circle." — https://en.wikipedia.org/wiki/Consistent_hashing
7. 랜데부 해싱은 최고 무작위 가중치(HRW) 알고리즘을 사용하여 일관된 해싱의 목표를 달성한다.
   - "It achieves the goals of consistent hashing using the very different highest random weight (HRW) algorithm." — https://en.wikipedia.org/wiki/Consistent_hashing
8. 일관된 해싱은 키와 노드를 동일한 원형 해시 공간(링)에 매핑한다.
   - "Consistent hashing maps both keys and nodes onto the same circular hash space (a "ring")." — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
9. N개의 노드 중 하나를 추가하거나 제거하면 전체 키 중 약 1/N의 키만 이동한다.
   - "The critical property: adding or removing one node from N nodes only moves ~1/N of keys, not all of them." — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
10. 단순 모듈로 해싱을 사용하면 노드 추가 시 거의 모든 키가 재매핑되는 문제가 발생한다.
   - "With simple modulo hashing ( partition = hash(key) % N ), adding one node to a 100-node cluster remaps nearly all keys." — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
11. 새로운 노드가 추가되면 이전 노드로부터 해당 노드의 호(arc)에 해당하는 키만 소유하게 된다.
   - "When a new node joins, it takes ownership only of keys in its arc from the previous node." — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
12. 노드가 제거되면 해당 노드의 키는 다음 시계 방향의 후속 노드로 전송된다.
   - "When a node leaves, its keys transfer to the next clockwise successor." — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
13. 키와 노드를 동일한 식별자 공간에 매핑하기 위해 동일한 해시 함수를 사용해야 한다.
   - "Use identical hash function (often SHA-1 or non-cryptographic like MurmurHash) to map both into large identifier space" — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
14. 각 클라이언트는 중앙 디렉토리 없이 독립적으로 키 배치를 계산할 수 있어 조정 오버헤드와 단일 장애점을 줄인다.
   - "Each client can independently compute key placement without central directory, reducing coordination overhead and single points of failure" — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
15. 50개의 노드로 구성된 클러스터에서 노드 하나를 롤아웃하면 키의 2%에만 영향을 미친다.
   - "rolling out one node in a 50 node cluster affects 2% of keys with no central coordinator" — https://www.systemoverflow.com/learn/partitioning-sharding/consistent-hashing/what-is-consistent-hashing-and-why-does-it-matter
16. 단순 해싱 방식은 클러스터 규모가 고정되어 있고 데이터 분포가 균등할 때는 잘 작동합니다.
   - "This approach works well when the size of the cluster is fixed, and the data distribution is even." — https://bytebytego.com/guides/consistent-hashing/
17. 새로운 서버가 추가되거나 기존 서버가 제거되면 단순 해싱은 많은 데이터 이동과 캐시 미스를 유발합니다.
   - "But when new servers get added to meet new demand, or when existing servers get removed, it triggers a storm of misses and a lot of objects to be moved." — https://bytebytego.com/guides/consistent-hashing/
18. 일관된 해싱(Consistent Hashing)은 서버 수의 변화에도 대부분의 객체가 동일한 서버에 할당되도록 하는 기술입니다.
   - "The goal of consistent hashing is simple. We want almost all objects to stay assigned to the same server even as the number of servers changes." — https://bytebytego.com/guides/consistent-hashing/
19. 일관된 해싱은 서버의 이름이나 IP 주소를 해시하여 링(ring) 위에 배치하는 방식을 사용합니다.
   - "As shown in the diagram, using a hash function, we hash each server by its name or IP address, and place the server onto the ring." — https://bytebytego.com/guides/consistent-hashing/
20. 특정 객체의 서버를 찾기 위해서는 링 위에서 객체 키의 위치부터 시계 방향으로 서버가 나올 때까지 이동합니다.
   - "To locate the server for a particular object, we go clockwise from the location of the object key on the ring until a server is found." — https://bytebytego.com/guides/consistent-hashing/
21. 링에 새로운 서버를 추가할 경우, 해당 서버가 시계 방향으로 처음 만나는 키들만 이동하면 됩니다.
   - "Here we insert a new server s4 to the left of s0 on the ring. Note that only k0 needs to be moved from s0 to s4. This is because s4 is the first server k0 encounters by going clockwise from k0’s position on the ring." — https://bytebytego.com/guides/consistent-hashing/
22. Amazon DynamoDB와 Apache Cassandra는 데이터 재균형 시 데이터 이동을 최소화하기 위해 일관된 해싱을 사용합니다.
   - "Amazon DynamoDB and Apache Cassandra: minimize data movement during rebalancing" — https://bytebytego.com/guides/consistent-hashing/
23. Akamai와 같은 콘텐츠 전송 네트워크는 엣지 서버들에 웹 콘텐츠를 균등하게 분산시키기 위해 이 기술을 사용합니다.
   - "Content delivery networks like Akamai: distribute web contents evenly among the edge servers" — https://bytebytego.com/guides/consistent-hashing/
24. 일반적인 해싱 방식은 서버가 추가되거나 제거될 때 기존 매핑이 깨져 모든 데이터를 재매핑하고 이동시켜야 하는 문제가 있다.
   - "If we module against the new number of servers instead, all the existing mappings get broken with the result that all existing data needs to be remapped and migrated to different servers." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
25. 일관된 해싱(Consistent Hashing)은 서버를 해시 공간의 원형 구조 위에 배치하여 시스템의 수평적 확장을 가능하게 한다.
   - "The consistent hashing approach requires the following steps: Place the servers in the circular space. We use an hash function to put the initial list of servers into specific places on the circular space." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
26. 일관된 해싱에서 가상 노드는 재균형 프로세스를 빠르게 하고, 결함 허용 및 이기종 서버 관리를 용이하게 한다.
   - "virtual nodes divide the hash circular space into smaller subranges, speeding up the rebalancing process after adding or removing nodes because the keys to be reassigned involves multiple physical servers instead of one." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
27. 랑데뷰 해싱(Rendezvous Hashing)은 각 키에 대해 모든 가능한 서버의 순위를 계산하여 가장 높은 순위의 서버에 키를 할당한다.
   - "The basic idea is to calculate a ranking of all the possible servers for each key using some logic. Each key is assigned to the server with highest ranking for that key." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
28. 랑데뷰 해싱은 서버가 추가되거나 제거될 때 해당 서버와 관련된 키들만 영향을 받는다.
   - "When adding or removing a server S, only the keys for which the S has highest ranking are affected." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
29. 랑데뷰 해싱은 키와 서버를 함께 해싱하여 정렬하는 방식으로 구현할 수 있어 일관된 해싱보다 구현이 더 간단하다.
   - "Rendezvous hashing is much simpler to implement than consistent hashing in practice. You can easily get a unique list of servers for each key by hashing the key together with the server and sort the servers based on the hash values." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
30. 조회 시간 측면에서 일관된 해싱은 O(log(NV))의 시간이 걸리지만, 랑데뷰 해싱은 O(N)의 시간이 소요된다.
   - "Consistent hashing uses typically binary search to map a key to the closest server in the circular space. So each query takes O(log(NV)) time, where N is the number of servers and V the number of virtual nodes for each server. Rendezvouz hashing takes typically O(N) because we have to calculate the hash for each key-server combination." — https://www.francofernando.com/blog/distributed-systems/2021-12-24-distributed-hashing/
