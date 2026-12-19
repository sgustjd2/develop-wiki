---
title: Play App Signing and App Integrity
aka: []
category: security
level: beginner
summary: Play Integrity API를 통해 기기의 무결성을 검증하고 보안이 중요한 앱의 위협을 확인하며, Play 앱 서명을
  관리하는 기술입니다.
tags:
  - google-play
  - play-integrity-api
  - app-integrity
  - security
related: []
sources:
  - https://en.wikipedia.org/wiki/Play_Integrity_API
  - https://developer.android.com/google/play/integrity/overview
  - https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
  - https://developer.android.com/google/play/integrity?hl=fa
updatedAt: 2026-12-20
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-20 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): Play App Signing 과 앱 출처 (Play App Signing and App Integrity)

## Play Integrity API 개요

Play Integrity API는 보안이 중요한 애플리케이션을 지원하고 DRM을 강제하기 위해 Google Play Services에서 제공하는 여러 API로 구성됩니다. (근거 1)

이 API는 DroidGuard라고 불리는 환경을 사용하여 인증(authentication)을 수행합니다. (근거 2)

SafetyNet Attestation API는 기기의 무결성이 손상되지 않았음을 검증하는 기능을 제공하며, Google은 2025년 1월 말까지 이를 Play Integrity API로 교체할 계획이었습니다. (근거 3, 7)

Play Integrity API는 하드웨어 기반 보안 신호를 사용하여 공격과 우회에 대한 높은 복원력을 가집니다. (근거 14)

## 기기 무결성 검증 및 판정

검증 과정에서 API는 부트로더 잠금 해제 상태, ROM 서명, 커널 문자열 등을 확인하며, AVB2.0 및 dm-verity attestations를 사용합니다. (근거 6)

appIntegrity 판정은 Google Play가 인식하는 수정되지 않은 바이너리와 상호작용하고 있는지 확인하는 데 도움을 줍니다. (근거 19)

MEETS_STRONG_INTEGRITY는 하드웨어 기반 보안 신호와 최신 보안 패치를 요구하는 가장 높은 기기 신뢰 계층입니다. (근거 20)

사용자가 보안 전송을 시도할 때 기기가 무결성 검사를 통과하지 못하면, 앱은 사용자에게 Google Play를 통한 설치와 같은 문제 해결을 요청하는 복구 대화 상자를 표시합니다. (근거 29)

## API 요청 및 제한 사항

Standard API 요청은 온디바이스 캐싱을 사용하며 Google Play가 특정 유형의 공격에 대한 보호를 위임합니다. 반면 Classic API 요청은 새로운 평가를 시작하기 때문에 Standard 요청보다 더 많은 사용자 데이터와 배터리를 사용합니다. (근거 15, 16)

Standard API 요청의 최소 요구 Android SDK 버전은 Android 7.0 (API level 24) 이상입니다. (근거 17)

기본적으로 앱은 모든 설치를 통틀어 하루에 최대 10,000개의 총 요청을 보낼 수 있습니다. (근거 18)

이러한 인증 기능은 Google Play Services에 의해 제공되므로 AOSP와 같은 무료 Android 환경에서는 사용할 수 없습니다. (근거 8)

integrity 판정 결과를 캐싱하면 공격자가 좋은 기기의 판정 결과를 다른 환경에서 재사용하는 프록시 공격의 위험이 커집니다. (근거 21)

## 개발자 구현 및 설정

개발자는 Play Console에서 자동 보호 기능을 켤 수 있으며, Play Integrity API를 활성화할 때 MEETS_STRONG_INTEGRITY와 같은 선택적 판정(verdicts)의 팝업을 활성화할 수 있습니다. (근거 10, 27)

Play Integrity API를 사용하려면 Google Cloud 프로젝트와 Google Play 앱 항목 간의 연결을 수립해야 합니다. (근거 26)

개발자는 Android Studio를 사용하여 앱에 서명하는 방법을 익힐 수 있으며, Google Play Console의 도움말 센터를 통해 Play 앱 서명에 대해 더 자세히 알아볼 수 있습니다. (근거 11, 12)

개발자는 Google Play Console에서 더 강력한 암호화 기술을 가진 새로운 앱 서명 키를 사용하는 방법을 확인할 수 있습니다. (근거 13)

프로덕션 앱에 통합할 때는 HTTPS를 사용하여 네트워크 계층을 보호해야 합니다. (근거 24)

개발자는 Play Integrity API를 특정 비즈니스 리스크에 맞게 조정된 다층적 방지 전략 내의 하나의 신호로 취급해야 합니다. (근거 23)

## 검토용 근거 (공개 전 삭제)

1. Play Integrity API는 보안이 중요한 애플리케이션을 지원하고 DRM을 강제하기 위해 Google Play Services에서 제공하는 여러 API로 구성됩니다.
   - "Play Integrity API (formerly known as SafetyNet ) [ 1 ] consists of several application programming interfaces (APIs) offered by the Google Play Services to support security sensitive applications and enforce DRM ." — https://en.wikipedia.org/wiki/Play_Integrity_API
2. 이 API는 DroidGuard라고 불리는 환경을 사용하여 인증을 수행합니다.
   - "It uses an environment called DroidGuard to perform the attestation ." — https://en.wikipedia.org/wiki/Play_Integrity_API
3. SafetyNet Attestation API는 기기의 무결성이 손상되지 않았음을 검증하는 기능을 제공합니다.
   - "The SafetyNet Attestation API, [ 3 ] one of the APIs under the SafetyNet umbrella, provides verification that the integrity of the device is not compromised." — https://en.wikipedia.org/wiki/Play_Integrity_API
4. LineageOS와 같은 비공식 ROM은 인증에 실패하여 API를 요구하는 제3자 앱(주로 은행 앱)의 사용을 제한할 수 있습니다.
   - "In practice, non-official ROMs such as LineageOS fail the attestation and thus prevent the user from using a non-compliant ROM with third-party apps (mainly banking) that require the API." — https://en.wikipedia.org/wiki/Play_Integrity_API
5. 이 API는 Google 서버와의 네트워크 연결이 필요하며 하드웨어 서명을 검증합니다.
   - "It requires a network connection to Google servers and validates the hardware signatures." — https://en.wikipedia.org/wiki/Play_Integrity_API
6. 검증 과정에서 API는 부트로더 잠금 해제 상태, ROM 서명, 커널 문자열 등을 확인합니다.
   - "Amongst the checks, the API looks for bootloader unlock status, ROM signatures, kernel strings, it also uses AVB2.0 and dm-verity attestations." — https://en.wikipedia.org/wiki/Play_Integrity_API
7. Google은 2025년 1월 말까지 SafetyNet Attestation API를 Play Integrity API로 교체할 계획이었습니다.
   - "As of 6  October   2023 , [ update ] Google planned to replace it with the Play Integrity API by the end of January 2025." — https://en.wikipedia.org/wiki/Play_Integrity_API
8. 이러한 인증 기능은 Google Play Services에 의해 제공되므로 AOSP와 같은 무료 Android 환경에서는 사용할 수 없습니다.
   - "These attestations are offered by Google Play Services and thus are not available on free Android environments, like AOSP ." — https://en.wikipedia.org/wiki/Play_Integrity_API
9. 개발자는 Play Integrity API를 사용하여 앱의 보안 고려 사항과 권장 사항을 검토하고 통합을 시작할 수 있습니다.
   - "با نحوه عملکرد Play Integrity API آشنا شوید، ملاحظات امنیتی و روش‌های توصیه‌شده را مرور کنید، و یکپارچه‌سازی را شروع کنید." — https://developer.android.com/google/play/integrity?hl=fa
10. 개발자는 Play Console에서 자동 보호 기능을 켤 수 있습니다.
   - "می‌توانید محافظت را در «کنسول Play» خودتان روشن کنید." — https://developer.android.com/google/play/integrity?hl=fa
11. 개발자는 Android Studio를 사용하여 앱에 서명하는 방법을 익힐 수 있습니다.
   - "با مفاهیم کلیدی مربوط به امضای برنامه، نحوه امضا کردن برنامه بااستفاده از «استودیو Android»، و نحوه پیکربندی «امضای برنامه» Play آشنا شوید." — https://developer.android.com/google/play/integrity?hl=fa
12. 개발자는 Google Play Console의 도움말 센터를 통해 Play 앱 서명에 대해 더 자세히 알아볼 수 있습니다.
   - "در مرکز راهنمایی «کنسول Google Play»، درباره استفاده از «امضای برنامه» Play بیشتر بدانید." — https://developer.android.com/google/play/integrity?hl=fa
13. 개발자는 Google Play Console에서 더 강력한 암호화 기술을 가진 새로운 앱 서명 키를 사용하는 방법을 확인할 수 있습니다.
   - "در مرکز راهنمایی «کنسول Google Play»، با نحوه شروع استفاده از کلید امضای جدید و قوی‌تر ازنظر رمزنگاری آشنا شوید." — https://developer.android.com/google/play/integrity?hl=fa
14. Play Integrity API는 하드웨어 기반 보안 신호를 사용하여 공격과 우회에 대한 높은 복원력을 가집니다.
   - "When the Play Integrity API assesses an environment, it uses hardware-backed security signals that are highly resilient to attacks and circumvention." — https://developer.android.com/google/play/integrity/overview
15. Standard API 요청은 온디바이스 캐싱을 사용하며 Google Play가 특정 유형의 공격에 대한 보호를 위임합니다.
   - "Standard requests make use of smart on-device caching while delegating protection against certain types of attack to Google Play." — https://developer.android.com/google/play/integrity/overview
16. Classic API 요청은 새로운 평가를 시작하기 때문에 Standard 요청보다 더 많은 사용자 데이터와 배터리를 사용합니다.
   - "Classic requests use more of the user's data and battery than standard requests because they initiate a fresh assessment" — https://developer.android.com/google/play/integrity/overview
17. Standard API 요청의 최소 요구 Android SDK 버전은 Android 7.0 (API level 24) 이상입니다.
   - "Minimum Android SDK required * Android 7.0 (API level 24) or higher" — https://developer.android.com/google/play/integrity/overview
18. 기본적으로 앱은 모든 설치를 통틀어 하루에 최대 10,000개의 총 요청을 보낼 수 있습니다.
   - "By default, your app can make up to 10,000 total requests per day across all installs." — https://developer.android.com/google/play/integrity/overview
19. appIntegrity 판정은 Google Play가 인식하는 수정되지 않은 바이너리와 상호작용하고 있는지 확인하는 데 도움을 줍니다.
   - "The appIntegrity verdict helps you determine whether you're interacting with your unmodified binary that Google Play recognizes." — https://developer.android.com/google/play/integrity/overview
20. MEETS_STRONG_INTEGRITY는 하드웨어 기반 보안 신호와 최신 보안 패치를 요구하는 가장 높은 기기 신뢰 계층입니다.
   - "MEETS_STRONG_INTEGRITY (Android 13+): The highest device trust tier, requiring hardware-backed security signals and a recent security patch." — https://developer.android.com/google/play/integrity/overview
21. integrity 판정 결과를 캐싱하면 공격자가 좋은 기기의 판정 결과를 다른 환경에서 재사용하는 프록시 공격의 위험이 커집니다.
   - "Caching integrity verdicts increases the risk of proxying, which is an attack where a bad actor reuses a verdict from a good device for abusive purposes in another environment." — https://developer.android.com/google/play/integrity/overview
22. 이 샘플 앱은 기술적 통합을 위한 청사진으로서 교육 및 데모 목적으로 설계되었습니다.
   - "This sample app is designed for demonstration and educational purposes, as a blueprint for technical integration." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
23. 개발자는 Play Integrity API를 특정 비즈니스 리스크에 맞게 조정된 다층적 방지 전략 내의 하나의 신호로 취급해야 합니다.
   - "Developers should treat the Play Integrity API as one signal within a broader, multi-layered anti-abuse strategy tailored to their specific business risks." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
24. 프로덕션 앱에 통합할 때는 HTTPS를 사용하여 네트워크 계층을 보호해야 합니다.
   - "When integrating these concepts into your own production app, you should secure your network layer by using secure HTTPS ( https:// ) and avoid having cleartext permissions in your network_security_config.xml ." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
25. 샘플 앱을 처음부터 끝까지 실행하려면 Google Cloud 프로젝트 구성, Play Console 앱 등록, Node.js 서버 및 Android 클라이언트 설정이 필요합니다.
   - "To run the Sample App end-to-end, you must configure a Google Cloud project, register your app in the Google Play Console, and set up both the local Node.js server and the Android client." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
26. Play Integrity API를 사용하려면 Google Cloud 프로젝트와 Google Play 앱 항목 간의 연결을 수립해야 합니다.
   - "First, establish the connection between your Google Cloud project and your Google Play app entry." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
27. Play Console에서 Play Integrity API를 활성화할 때 MEETS_STRONG_INTEGRITY와 같은 선택적 판정(verdicts)의 팝업을 활성화할 수 있습니다.
   - "Enable the population of the following optional verdicts within the same section: MEETS_STRONG_INTEGRITY MEETS_BASIC_INTEGRITY Device attributes App access risk Play Protect" — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
28. 테스트 구성 변경 사항은 반영되는 데 최대 1~2시간이 걸릴 수 있습니다.
   - "Propagation time varies depending on multiple factors, but changes should be reflected in about 1-2 hours at the longest." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
29. 사용자가 보안 전송을 시도할 때 기기가 무결성 검사를 통과하지 못하면 사용자에게 문제 해결을 요청하는 복구 대화 상자가 나타납니다.
   - "When a user attempts to submit a secure transfer, the app requests an integrity token. If the device fails the integrity checks (e.g., a compromised device or unlicensed app), a remediation dialog prompts the user to resolve the issue (such as installing from Google Play)." — https://github.com/android/security-samples/tree/main/PlayIntegrityAPI
30. Play Integrity API를 사용하면 중요한 사용자 작업 및 서버 요청 중에 위험한 기기와 보안 위협을 확인할 수 있습니다.
   - "Use Play Integrity API to check for risky devices and security threats during important user actions and server requests." — https://google.play/business/app-integrity/

## 근거 검증에서 뺀 문장 (공개 전 삭제)

- (근거에 없는 수치 3) LineageOS와 같은 비공식 ROM은 인증에 실패하여 API를 요구하는 제3자 앱(주로 은행 앱)의 사용을 제한할 수 있습니다.

## 형식 문제 (공개 전 수정)

- title 에 한국어 없음
