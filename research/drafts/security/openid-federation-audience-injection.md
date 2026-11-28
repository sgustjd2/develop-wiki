---
title: OpenID Federation 과 Audience Injection
aka: []
category: security
level: intermediate
summary: Audience Injection은 OAuth 2.0 및 OpenID Connect 등 웹 기반 인증 및 인가 프로토콜에서
  발생하는 취약점입니다. 서명 기반 클라이언트 인증의 Audience 처리 메커니즘을 악용하여 사용자를 사칭하고 무단 액세스를 획득할 수
  있습니다.
tags:
  - oauth-2.0
  - openid-connect
  - fapi
  - audience-injection
related: []
sources:
  - https://eprint.iacr.org/2025/629
updatedAt: 2026-11-29
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-11-29 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): OpenID Federation 과 Audience Injection (OpenID Connect Federation and Audience Injection Attacks)

## Audience Injection 공격 개요

Audience Injection 공격은 OAuth 2.0, OpenID Connect, FAPI를 포함하여 널리 사용되는 웹 기반 인증(authentication) 및 인가(authorization) 프로토콜에 영향을 미치는 새로운 유형의 취약점입니다. (근거 1)

이 공격은 서명 기반 클라이언트 인증 메커니즘에서 Audience를 처리하는 핵심 보안 메커니즘의 중대한 약점을 악용합니다. (근거 2)

## 공격 메커니즘 및 영향

이 취약점은 이러한 메커니즘이 둘 이상의 서버 엔드포인트에서 사용될 때 공격자가 근본적인 보안 목표를 침해할 수 있도록 합니다. (근거 3)

공격자는 이 공격을 통해 사용자를 사칭하고, 민감한 애플리케이션을 위해 특별히 설계된 고보안 프로토콜 제품군에서도 사용자의 리소스에 대한 무단 액세스를 획득할 수 있습니다. (근거 4)

## 취약점 공개 및 대응

해당 취약점들은 관련 표준화 기구에 책임감 있게 공개되었으며, 기구들은 그 심각성을 인정했습니다. (근거 5)

연구진은 표준화 기구와 협력하여 수정 사항을 개발하고 조정된 대응을 지원했습니다. (근거 6)

## 검토용 근거 (공개 전 삭제)

1. Audience Injection 공격은 OAuth 2.0, OpenID Connect, FAPI 등을 포함하여 널리 사용되는 웹 기반 인증 및 인가 프로토콜에 영향을 미치는 새로운 유형의 취약점입니다.
   - "We introduce audience injection attacks, a novel class of vulnerabilities that impact widely used Web-based authentication and authorization protocols, including OAuth 2.0, OpenID Connect, FAPI, CIBA, the Device Authorization Grant, and various well-established extensions, such as Pushed Authorization Requests, Token Revocation, Token Introspection, and their numerous combinations." — https://eprint.iacr.org/2025/629
2. 이 공격은 서명 기반 클라이언트 인증 메커니즘에서 'Audience'를 처리하는 핵심 보안 메커니즘의 중대한 약점을 악용합니다.
   - "Audience injection attacks exploit a critical weakness in a core security mechanism of these protocols - the handling of so-called audiences in signature-based client authentication mechanisms." — https://eprint.iacr.org/2025/629
3. 이 취약점은 이러한 메커니즘이 둘 이상의 서버 엔드포인트에서 사용될 때 공격자가 근본적인 보안 목표를 침해할 수 있도록 합니다.
   - "This vulnerability allows attackers to compromise fundamental security objectives whenever these mechanisms are utilized across two or more server endpoints." — https://eprint.iacr.org/2025/629
4. 공격자는 이 공격을 통해 사용자를 사칭하고, 민감한 애플리케이션을 위해 특별히 설계된 고보안 프로토콜 제품군에서도 사용자의 리소스에 대한 무단 액세스를 획득할 수 있습니다.
   - "They enable the attacker to impersonate users and gain unauthorized access to their resources, even in high-security protocol families specifically designed for sensitive applications." — https://eprint.iacr.org/2025/629
5. 해당 취약점들은 관련 표준화 기구에 책임감 있게 공개되었으며, 기구들은 그 심각성을 인정했습니다.
   - "We responsibly disclosed these vulnerabilities to the relevant standardization bodies, which recognized their severity." — https://eprint.iacr.org/2025/629
6. 연구진은 표준화 기구와 협력하여 수정 사항을 개발하고 조정된 대응을 지원했습니다.
   - "In collaboration with these organizations, we developed fixes and supported a coordinated response, leading to an ongoing effort to update a dozen of standards, numerous major implementations, and far-reaching ecosystems." — https://eprint.iacr.org/2025/629
