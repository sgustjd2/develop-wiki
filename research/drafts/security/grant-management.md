---
title: Grant Management
aka:
  - 256-bit+ Typical Token Entropy [12]
category: security
level: intermediate
summary: 권한(capability)을 사용하여 객체 지정과 인가(authorization)를 하나의 전달 가능한 참조로 결합하는 보안
  모델입니다. 암시적 권한을 위조 불가능한 토큰으로 대체하여 최소 권한 원칙을 구현합니다.
tags:
  - security
  - capability-based-security
  - access-control
related: []
sources:
  - https://en.wikipedia.org/wiki/Capability-based_security
  - https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
  - https://scipedia.bohrium.com/en/sciencepedia/feynman/keyword/object_capability_model
updatedAt: 2026-12-13
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-13 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): Grant Management (Grant Management)

## 권한(Capability)의 정의와 구성

권한(capability)은 캡슐화된 객체 참조(protected object reference)로, 사용자 프로세스가 이를 보유함으로써 특정 방식으로 객체와 상호작용할 수 있는 권한을 부여합니다. (근거 1)

권한은 고유한 객체 식별자와 하나 이상의 권리 세트로 논리적으로 구성됩니다. (근거 2)

권한은 객체 지정과 인가(authorization)를 하나의 전달 가능한 참조로 결합합니다. (근거 10)

권한 토큰은 암호학적으로 보호된 참조로서 신뢰할 수 없는 프로세스에 의해 추측되거나 위조될 수 없습니다. (근거 11)

토큰의 전형적인 엔트로피는 256비트 이상입니다. (근거 12)

## 권한 기반 보안 모델의 특징

권한 기반 보안은 통신 가능하고 위조할 수 없는 권한 토큰이 객체와 소유자에게 허용된 접근 권한 세트를 참조하는 보안 모델입니다. (근거 8)

이 모델은 암시적 권한(ambient authority)을 위조 불가능한 통신 가능 토큰으로 대체하여 설계 단계부터 최소 권한 원칙을 보장하는 분산 시스템을 위한 기초적인 보안 패러다임입니다. (근거 9)

객체의 지정과 접근 권한을 결합함으로써 혼란스러운 대리인(confused deputy) 문제를 해결합니다. (근거 14)

## 권한의 전달과 축소(Attenuation)

권한을 보유한 프로그램은 권한을 다른 프로그램에 전달하거나, 권한을 축소하거나, 삭제하는 등의 기능을 수행할 수 있습니다. (근거 3)

권한의 축소(attenuation)를 통해 프로그램이 더 강력한 캡슐리티로부터 더 약한 권한을 생성하고 위임할 수 있게 함으로써 최소 권한의 원칙을 실현합니다. (근거 15)

프로세스는 자신이 가진 권한을 가진 하위 시스템에 권한을 전달할 수 있으며, 이러한 축소(attenuation)는 권한 관리자나 커널에 의해 강제됩니다. (근거 13)

예를 들어, 애플리케이션은 특정 영역에 대해 쓰기 권한만 있는 축소된 캡슐리티를 생성하여 자식 프로세스에 위임할 수 있습니다. (근거 16)

## Capsicum의 구현

Capsicum의 캡슐리티는 파일 디스크립터의 정교한 형태이며 프로세스 간에 위임 가능한 권한입니다. (근거 5)

Capsicum의 캡슐리티 모드에서 프로세스는 전역 네임스페이스를 사용하여 객체를 찾을 수 없으며, 대신 상속받거나 위임받아야 합니다. (근거 6)

반면 POSIX의 캡슐리티는 프로세스 간에 전달될 수 없는 조립된(coarse-grained) 특권입니다. (근거 7)

보안 정책의 무결성을 유지하기 위해 운영체제는 시스템 내 캡슐리티에 대해 특정 작업만 발생하도록 보장해야 합니다(MUST). (근거 4)

## 검토용 근거 (공개 전 삭제)

1. 캡슐화된 객체 참조인 캡슐리티는 사용자 프로세스가 이를 보유함으로써 특정 방식으로 객체와 상호작용할 수 있는 권한을 부여합니다.
   - "A capability is defined to be a protected object reference which, by virtue of its possession by a user process, grants that process the capability (hence the name) to interact with an object in certain ways." — https://en.wikipedia.org/wiki/Capability-based_security
2. 캡슐리티는 고유한 객체 식별자와 하나 이상의 권리 세트로 논리적으로 구성됩니다.
   - "The capability logically consists of a reference that uniquely identifies a particular object and a set of one or more of these rights." — https://en.wikipedia.org/wiki/Capability-based_security
3. 캡슐리티를 보유한 프로그램은 권한을 다른 프로그램에 전달하거나, 권한을 축소하거나, 삭제하는 등의 기능을 수행할 수 있습니다.
   - "programs possessing capabilities can perform functions on them, such as passing them on to other programs, converting them to a less-privileged version, or deleting them." — https://en.wikipedia.org/wiki/Capability-based_security
4. 보안 정책의 무결성을 유지하기 위해 운영체제는 시스템 내 캡슐리티에 대해 특정 작업만 발생하도록 보장해야 합니다.
   - "The operating system must ensure that only specific operations can occur to the capabilities in the system, in order to maintain the integrity of the security policy." — https://en.wikipedia.org/wiki/Capability-based_security
5. Capsicum의 캡슐리티는 파일 디스크립터의 정교한 형태이며 프로세스 간에 위임 가능한 권한입니다.
   - "Capsicum capabilities are a refined form of file descriptor, a delegable right between processes and additional object types beyond classic POSIX, such as processes, can be referenced via capabilities." — https://en.wikipedia.org/wiki/Capability-based_security
6. Capsicum의 캡슐리티 모드에서 프로세스는 전역 네임스페이스를 사용하여 객체를 찾을 수 없으며, 대신 상속받거나 위임받아야 합니다.
   - "In Capsicum capability mode, processes are unable to utilize global namespaces (such as the filesystem namespace) to look up objects, and must instead inherit or be delegated them." — https://en.wikipedia.org/wiki/Capability-based_security
7. POSIX의 캡슐리티는 프로세스 간에 전달될 수 없는 조립된(coarse-grained) 특권입니다.
   - "The latter are coarse-grained privileges that cannot be transferred between processes." — https://en.wikipedia.org/wiki/Capability-based_security
8. 권한 기반 보안은 통신 가능하고 위조할 수 없는 권한 토큰이 객체와 소유자에게 허용된 접근 권한 세트를 참조하는 보안 모델이다.
   - "A security model where a communicable, unforgeable token of authority references an object and the set of access rights permitted to the holder." — https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
9. 이 모델은 분산 시스템을 위한 기초적인 보안 패러다임으로, 암시적 권한(ambient authority)을 위조 불가능한 통신 가능 토큰으로 대체하여 설계 단계부터 최소 권한 원칙을 보장한다.
   - "A foundational security paradigm for distributed systems that replaces ambient authority with unforgeable, communicable tokens, ensuring the principle of least privilege by construction." — https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
10. 권한(capability)은 객체 지정과 권한 부여를 하나의 전달 가능한 참조로 결합한다.
   - "Unlike access control lists (ACLs) that rely on ambient authority and identity, a capability combines both designation and authorization into a single, transferable reference." — https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
11. 권한 토큰은 암호학적으로 보호된 참조로서 신뢰할 수 없는 프로세스에 의해 추측되거나 위조될 수 없다.
   - "A capability is a cryptographically protected reference that cannot be guessed, forged, or fabricated by an untrusted process." — https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
12. 토큰의 전형적인 엔트로피는 256비트 이상이다.
   - "256-bit+ Typical Token Entropy" — https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
13. 권한은 권한 관리자나 커널에 의해 강제되며, 프로세스는 자신이 가진 권한을 가진 권한을 가진 하위 시스템에 전달할 수 있다.
   - "Attenuation is enforced by the capability manager or kernel , not the recipient" — https://inferensys.com/glossary/agentic-threat-modeling/secure-inter-agent-communication/capability-based-security
14. 이 모델은 객체의 지정과 해당 객체에 접근할 수 있는 권한을 결합하여 혼란스러운 대리인(confused deputy) 문제를 해결합니다.
   - "By fusing the designation of an object with the permission to access it, the model elegantly solves the persistent "confused deputy problem."" — https://scipedia.bohrium.com/en/sciencepedia/feynman/keyword/object_capability_model
15. 권한의 축소(attenuation)를 통해 프로그램이 더 강력한 캡처빌리티로부터 더 약한 권한을 생성하고 위임할 수 있게 함으로써 최소 권한의 원칙을 실현합니다.
   - "It enables practical application of the Principle of Least Privilege through attenuation, allowing programs to create and delegate less-powerful capabilities from more-powerful ones." — https://scipedia.bohrium.com/en/sciencepedia/feynman/keyword/object_capability_model
16. 캡처빌리티 기반 GUI에서 애플리케이션은 특정 영역에 대해 쓰기 권한만 있는 축소된 캡처빌리티를 생성하여 자식 프로세스에 위임할 수 있습니다.
   - "If this application wants to display a video, it can create a child process—a video player—and delegate to it a new, attenuated capability. This new capability might grant the right to write_pixels within a rectangular sub-region of the main window" — https://scipedia.bohrium.com/en/sciencepedia/feynman/keyword/object_capability_model

## 형식 문제 (공개 전 수정)

- title 에 한국어 없음
