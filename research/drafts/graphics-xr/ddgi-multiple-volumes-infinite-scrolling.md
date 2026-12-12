---
title: DDGI 다중 볼륨·무한 스크롤 (Dynamic Diffuse Global Illumination (DDGI) with
  Multiple Volumes and Infinite Scrolling)
aka: []
category: graphics-xr
level: intermediate
summary: DDGI는 irradiance probes를 기반으로 실시간 레이 트레이싱의 이점을 제공하며, 카메라 이동에 따라 프로브 볼륨을
  스크롤하여 GI 커버리지를 유지하는 기술입니다.
tags:
  - ddgi
  - global-illumination
  - ray-tracing
  - infinite-scrolling
related: []
sources:
  - https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
  - https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
  - https://developer.nvidia.com/blog/an-engineers-guide-to-integrating-ddgi/
  - https://github.com/NVIDIAGameWorks/RTXGI-DDGI
updatedAt: 2026-12-13
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-13 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): DDGI 다중 볼륨·무한 스크롤 (Dynamic Diffuse Global Illumination (DDGI) with Multiple Volumes and Infinite Scrolling)

## DDGI 알고리즘 구성

DDGI 알고리즘은 SDK가 처리하는 단계와 애플리케이션이 처리해야 하는 단계로 구성된다. SDK는 Probe Irradiance and Distance Updates (Blending), Probe Irradiance and Distance Border Updates, Probe Classification, Probe Relocation 단계를 처리한다. 반면 애플리케이션은 Probe ray tracing과 Probe sampling (probe ray tracing 및 screen-space indirect light gather 단계)을 직접 구현하여 처리해야 한다. (근거 1, 2)

## 프로브 볼륨 및 무한 스크롤

DDGI 프로브는 카메라 주변에 배치되며 전체 장면을 커버하기 위해 일련의 캐스케이드(cascades)로 분할된다. 카메라가 장면을 이동할 때 GI 커버리지를 유지하기 위해 프로브가 스크롤된다. Flax의 구현은 최대 4개의 캐스케이드와 함께 자동으로 스크롤되는 프로브 볼륨을 사용한다. 이때 카메라에 가까운 캐스케드는 먼 캐스케이드에 비해 더 자주 업데이트된다. (근거 9, 10, 11, 12)

무한 볼륨 스크롤 기능이 활성화된 경우, DDGIGetScrollingProbeIndex를 사용하여 프로브 인덱스를 조정해야 한다. IsVolumeMovementScrolling 함수는 해당 볼륨의 무한 스크롤 이동 기능이 활성화되어 있는지 여부를 반환한다. DDGIGetScrollingProbeIndex 함수는 볼륨의 무한 스크롤 오프셋을 고려하여 조정된 프로브 인덱스를 반환한다. (근거 4, 5, 6)

## 데이터 구조 및 리소스

DDGIVolumeDescGPU 구조체는 GPU 코드의 셰이더 함수에서 사용되는 DDGIVolume의 런타임 파라미터를 포함한다. DDGIVolumeResources 구조체는 볼륨의 probe irradiance, distance, probe data texture 배열과 바이리니어 샘플러를 포함하는 래퍼 구조체이다. (근거 3, 8)

GI 거리 외부의 먼 장면은 하늘의 앰비언트 이라디언스를 사용하는 폴백 프로브를 사용한다. 프로브는 프로브 상태와 업데이트 중 계산된 이라디언스의 분산에 따라 가변적인 레이 카운트를 사용하며, GI 품질 설정은 매 프레임 프로브에서 발사될 수 있는 레이의 양을 제어한다. (근거 13, 14, 15)

## 기술적 특징 및 요구 사항

레이 트레이싱된 이라디언스 필드는 빛 샘(light leaking) 현상을 방지하고 레이 트레이싱 업데이트를 가속화함으로써 기존의 이라디언스 라이트 프로브를 업그레이드한다. 이를 통해 프로브가 벽 내부나 벽의 잘못된 쪽에 위치하는 문제를 해결할 수 있다. (근거 17, 20)

알고리즘 구현을 위해서는 Microsoft DirectX Raytracing 또는 Vulkan Ray Tracing과 같은 GPU 레이 트레이싱을 지원하는 그래픽 API와 플랫폼이 필요하다. GPU 레이 트레이싱을 지원하는 개발 장비에서 조명 데이터를 저장한 후, 지원하지 않는 플랫폼에서 런타임에 해당 (정적) 조명 데이터를 로드하는 것이 가능하다. (근거 23, 24)

## 검토용 근거 (공개 전 삭제)

1. DDGI 알고리즘은 SDK가 처리하는 단계와 애플리케이션이 처리해야 하는 단계로 구성됩니다.
   - "As discussed in the Integration Guide , the DDGI algorithm is composed of a few steps. The SDK handles the following steps of the DDGI algorithm: Probe Irradiance and Distance Updates (also called Blending) Probe Irradiance and Distance Border Updates Probe Classification Probe Relocation" — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
2. 애플리케이션은 프로브 레이 트레이싱과 프로브 샘플링 단계를 직접 구현하여 처리해야 합니다.
   - "As a result, the application is responsible for handling the following steps of the DDGI algorithm: Probe ray tracing Probe sampling (in probe ray tracing and the screen-space indirect light gather)" — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
3. DDGIVolumeDescGPU 구조체는 GPU 코드의 셰이더 함수에서 사용되는 DDGIVolume의 런타임 파라미터를 포함합니다.
   - "This structure contains the runtime parameters of a DDGIVolume that are used by shader functions in GPU code." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
4. IsVolumeMovementScrolling 함수는 해당 볼륨의 무한 스크롤 이동 기능이 활성화되어 있는지 여부를 반환합니다.
   - "bool IsVolumeMovementScrolling (DDGIVolumeDescGPU volume) Returns true if the provided volume's infinite scrolling movement feature is enabled." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
5. DDGIGetScrollingProbeIndex 함수는 볼륨의 무한 스크롤 오프셋을 고려하여 조정된 프로브 인덱스를 반환합니다.
   - "int DDGIGetScrollingProbeIndex (int3 probeCoords, DDGIVolumeDescGPU volume) Returns an adjusted probe index that accounts for the volume's infinite scrolling offsets." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
6. 무한 볼륨 스크롤 기능이 활성화된 경우, DDGIGetScrollingProbeIndex를 사용하여 프로브 인덱스를 조정해야 합니다.
   - "The provided probe index should be adjusted for infinite volume scrolling using DDGIGetScrollingProbeIndex() if the feature is enabled." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
7. DDGIGetVolumeBlendWeight 함수는 월드 위치와 볼륨 쌍에 대해 [0, 1] 범위의 가중치 값을 계산합니다.
   - "Computes a weight value in the range [0, 1] for a world position and DDGIVolume pair." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
8. DDGIVolumeResources 구조체는 볼륨의 프로브 불변성(irradiance), 거리, 데이터 텍스처 배열과 바이리니어 샘플러를 포함하는 래퍼 구조체입니다.
   - "DDGIVolumeResources is a wrapper struct that contains a volume's probe irradiance, distance, and probe data texture arrays, along with a bilinear sampler." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI/blob/main/docs/ShaderAPI.md
9. DDGI 프로브는 카메라 주변에 배치되며 전체 장면을 커버하기 위해 일련의 캐스케이드로 분할됩니다.
   - "DDGI probes are placed around the camera and are split into a series of cascades to cover the whole scene." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
10. 카메라가 장면을 이동할 때 GI 커버리지를 유지하기 위해 프로브가 스크롤됩니다.
   - "When the camera moves though the scene, the probes are scrolled to maintain GI coverage." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
11. Flax의 DDGI 구현은 최대 4개의 캐스케이드와 함께 자동으로 스크롤되는 프로브 볼륨을 사용합니다.
   - "Flax's implementation of the DDGI algorithm uses custom a Software Ray Tracing solution and an automatically scrolled probes volume with up to 4 cascades ." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
12. 카메라에 가까운 캐스케드는 먼 캐스케이드에 비해 더 자주 업데이트됩니다.
   - "Cascades closer to the camera are update more often compared to far cascades." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
13. GI 거리 외부의 먼 장면은 하늘의 앰비언트 이라디언스를 사용하는 폴백 프로브를 사용합니다.
   - "Far-scene outside the GI Distance uses a fallback probe with ambient irradiance from the sky." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
14. 프로브는 프로브 상태와 업데이트 중 계산된 이라디언스의 분산에 따라 가변적인 레이 카운트를 사용합니다.
   - "Probes use variable-ray count based on probe state and variance of the irradiance calculated during probe update." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
15. GI 품질 설정은 매 프레임 프로브에서 발사될 수 있는 레이의 양을 제어합니다.
   - "GI Quality controls amount of rays that can be shoot from probes every frame." — https://docs.flaxengine.com/manual/graphics/lighting/gi/realtime.html
16. 하드웨어 가속 레이 트레이싱은 게임 비주얼과 아티스트 워크플로우를 개선하고 동적 지오메트리 및 라이팅을 지원하는 런타임 글로벌 일루미네이션 솔루션을 가능하게 합니다.
   - "Hardware-accelerated ray tracing enables runtime solutions for global illumination light leaking that improve game visuals, artist workflow, and support dynamic geometry and lighting." — https://developer.nvidia.com/blog/an-engineers-guide-to-integrating-ddgi/
17. 레이 트레이싱된 이라디언스 필드는 빛 샘 현상을 방지하고 레이 트레이싱 업데이트를 가속화함으로써 기존의 이라디언스 라이트 프로브를 업그레이드합니다.
   - "Ray-traced irradiance fields upgrade traditional irradiance light probes by avoiding light leaks and accelerating ray-traced updates." — https://developer.nvidia.com/blog/an-engineers-guide-to-integrating-ddgi/
18. 글로벌 일루미네이션의 빛 샘 현상은 게임 산업 아티스트들에게 지속적인 문제입니다.
   - "Global illumination light leaking is a persistent problem for artists in the game industry." — https://developer.nvidia.com/blog/an-engineers-guide-to-integrating-ddgi/
19. 기존의 빛 샘 현상 해결 방식은 수동 클리핑 지오메트리 생성이나 개별 프로브 이동과 같은 작업이 필요하여 시간이 많이 소요되고 지오메트리 반복 작업을 제한합니다.
   - "Fixing this issue typically requires tasks such as creating manual clipping geometry, moving individual probes, or changing lightmap parameterizations. These are time consuming, limit lighting and geometry iteration time, and only work for static geometry." — https://developer.nvidia.com/blog/an-engineers-guide-to-integrating-ddgi/
20. 레이 트레이싱된 이라디언스 필드를 사용하면 프로브가 벽 내부나 벽의 잘못된 쪽에 위치하는 문제를 해결할 수 있습니다.
   - "“Sometimes light probes end up inside of a wall, or sometimes they end up on the wrong side of a wall. We can fix this with ray-traced irradiance fields.”" — https://developer.nvidia.com/blog/an-engineers-guide-to-integrating-ddgi/
21. 현재 SDK는 NVIDIA Research와 협력 연구진이 발표한 DDGI(Dynamic Diffuse Global Illumination) 기반의 알고리즘 하나를 제공합니다.
   - "Although we aim for RTXGI to eventually provide a collection of global illumination algorithms, the current SDK provides one algorithm based on Dynamic Diffuse Global Illumination (DDGI) , first described in this academic publication from NVIDIA Research along with collaborators at McGill University and the University of Montreal." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI
22. DDGI는 irradiance probes를 기반으로 하므로 개발자가 큰 성능 저하 없이 실시간 레이 트레이싱의 이점을 도구와 애플리케이션에 도입하기에 이상적인 시작점입니다.
   - "Since DDGI is based on irradiance probes (the pre-computed variety are already commonly used in games), it is an ideal entry point for developers to bring the benefits of real-time ray tracing to their tools, technology, and applications without substantial performance penalties." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI
23. 알고리즘 구현을 위해서는 Microsoft DirectX Raytracing 또는 Vulkan Ray Tracing과 같은 GPU 레이 트레이싱을 지원하는 그래픽 API와 플랫폼이 필요합니다.
   - "Algorithm implementations provided here require graphics APIs and platforms with support for GPU ray tracing (e.g. Microsoft DirectX Raytracing or Vulkan Ray Tracing)." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI
24. GPU 레이 트레이싱을 지원하는 개발 장비에서 DDGI 알고리즘을 사용하여 조명 데이터를 저장한 후, 지원하지 않는 플랫폼에서 런타임에 해당 (정적) 조명 데이터를 로드하는 것이 가능합니다.
   - "That said, it is possible to use RTXGI's Dynamic Diffuse Global Illumination algorithm on development machines with GPU ray tracing support, store the lighting data, and then load the (static) lighting data at run-time on platforms without GPU ray tracing support." — https://github.com/NVIDIAGameWorks/RTXGI-DDGI
25. 하드웨어 요구 사항으로 DXR를 지원하는 GPU가 필요하며, NVIDIA DXR 지원 GPU 목록에는 RTX 4090, 4080, 3090, 2080 Ti 등이 포함됩니다.
   - "Any DXR capable GPU. NVIDIA DXR enabled GPUs are: RTX 4090, 4080 SUPER, 4080, 4070 Ti SUPER, 4070 Ti, 4070 SUPER, 4070, 4060 Ti, 4060 RTX 3090 Ti, 3090, 3080 Ti, 3080, 3070 Ti, 3070, 3060 Ti, 3060, 3050 Titan RTX RTX 2080 Ti, 2080 SUPER, 2080, 2070 SUPER, 2070, 2060 SUPER, 2060 GTX 1660 Ti, 1660 SUPER, 1660 Titan Xp GTX 1080 Ti, 1080, 1070 Ti, 1070, 1060 Ti, 1060 6GB (or higher)" — https://github.com/NVIDIAGameWorks/RTXGI-DDGI
26. Linux 소프트웨어 요구 사항으로는 Vulkan SDK 1.2.170 이상과 CMake 3.10 이상이 필요합니다.
   - "Vulkan SDK 1.2.170 or higher CMake 3.10 or higher" — https://github.com/NVIDIAGameWorks/RTXGI-DDGI
