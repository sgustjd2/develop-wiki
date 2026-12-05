---
title: 클라우드 VM 유지보수 이벤트와 시계(ClockBound·PTP)
aka: []
category: distributed-systems
level: intermediate
summary: 클라우드 VM의 유지보수 이벤트로 인한 시계 중단을 감지하고, PTP 및 NTP를 통해 시계 정확도를 측정 및 동기화하는
  ClockBound에 대한 설명입니다.
tags:
  - clockbound
  - ptp
  - ntp
  - vm
  - clockbound
  - vmclock
related: []
sources:
  - https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
  - https://aws.github.io/clock-bound/docs/concepts
  - https://aws.github.io/clock-bound/docs/daemon
  - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
updatedAt: 2026-12-06
---

> ⚠ 로컬 모델(gemma4:26b-a4b-64k) 자동 초안 — 2026-12-06 주간 조사. 사이트에 공개되지 않았다. 공개 전 Claude Code `review-drafts` 로 원문 대조·보강이 필요하다.
> 주제(backlog): 클라우드 VM 유지보수 이벤트와 시계(ClockBound·PTP) (ClockBound: Time Synchronization in Cloud Virtual Machines)

## 클라우드 VM의 시계 중단 문제

가상 머신(VM)에서는 유지보수 이벤트로 인해 시계가 중단되거나 기반이 되는 시계 하드웨어가 변경될 수 있으며, 이는 시간 동기화 소프트웨어가 세운 가정을 위반할 수 있다. (근거 2, 13)

VMClock은 ClockBound와 같은 사용자 공간 애플리케이션이 이러한 시계 중단을 인지하고 적절한 조치를 취할 수 있게 하는 메커니즘을 제공한다. (근거 3)

ClockBound는 /dev/vmclock0를 읽어 시계 중단을 감지하고 이를 시계 상태에 반영함으로써, 애플리케이션이 신뢰할 수 없는 시간에 따라 행동하는 것을 방지한다. (근거 14, 21)

## ClockBound의 구조와 동작

ClockBound는 오픈 소스 데몬이자 라이브러리이며, Linux 인스턴스에서만 지원된다. (근거 24, 25)

데몬의 아키텍처는 IO, 시계 동기화 알고리즘(Clock Sync Algorithm), 시계 상태(Clock State)의 세 가지 주요 구성 요소로 이루어져 있다. (근거 17)

ClockBound 데몬은 로컬 PTP 하드웨어 시계(PHC) 장치나 NTP 소스에 접근하여 시스템 시계를 동기화하며, 시계 상태, 시간 및 시계 오차 범위(Clock Error Bound, CEB)를 공유 메모리 세그먼트에 주기적으로 기록한다. (근거 1, 15)

시계 동기화 알고리즘은 하드웨어 발진기 카운터를 사용하여 로컬 시계 드리프트를 측정하고 이를 참조 타임스탬프와 비교하는 피드포워드(feed-forward) 알고리즘을 사용한다. (근거 6, 18)

데몬은 별도의 설정 없이 실행 가능하며, 환경 내에서 사용 가능한 참조 시간 소스를 자동으로 수집한다. (근거 16)

NTP를 사용할 경우, 데몬은 Amazon Time Sync Service와 time.aws.com을 읽도록 자동으로 구성된다. (근거 19)

## 시계 정확도 및 오차 범위(CEB)

시계 오차 범위(CEB)는 로컬 시계와 기준 시간(UTC) 사이의 최대 차이를 나타내는 시계 정확도 측정 지표이며, 기준 시계로부터 컴퓨터까지의 경로에서 누적된 모든 오차를 포함하는 최악의 경우를 보고한다. (근거 8, 9)

불확실성 창(window of uncertainty)은 데몬이 보고한 시간에 시계 오차 범위를 더하거나 뺀 값으로 정의된다. (근거 10)

두 노드의 불확실성 창이 겹치지 않으면 시간 순서가 확실하지만, 겹칠 경우 애플리케이션은 순서를 가정해서는 안 된다. (근거 11)

시계 상태가 'Synchronized(1)' 또는 'FreeRunning(2)'인 경우에만 오차 범위가 포함된 타임스탬프를 신뢰할 수 있다. (근거 12)

ClockBound은 EC2 인스턴스의 시계 정확도를 측정하여 특정 타임스탬프가 인스턴스의 현재 시계 기준으로 과거인지 미래인지 확인할 수 있게 한다. (근거 23)

## PTP 및 하드웨어 지원

ClockBound의 PHC 지원은 ENA 드라이버에서 활성화된 PHC 지원으로 제한된다. (근거 7, 20)

비-Amazon Linux 배포판에서는 ENA Linux 드라이버를 설치하고 PHC 지원이 활성화되도록 구성해야 한다. (근거 5)

Nitro System은 PTP 하드웨어 시계의 오차 범위를 계산하여 ENA 드라이버 sysfs 파일 시스템을 통해 EC2 인스턴스에서 사용할 수 있게 하며, 이 값은 나노초 단위로 직접 읽을 수 있다. (근거 28, 29)

PTP 하드웨어 시계는 NTP와 달리 chrony에 정확한 오차 범위 정보를 전달하지 않으므로, chrony와 같은 시간 데몬은 시계 오차 범위를 과소평가할 수 있다. (근거 26, 27)

직접 PTP 연결을 사용할 때 특정 시점의 정확한 시계 오차 범위를 계산하려면 chrony나 ClockBound의 오차 범위를 더해야 한다. (근거 30)

## 설정 및 유틸리티

ClockBound가 /dev/vmclock0를 사용하기 위해 필요한 경우 해당 파일에 읽기 권한을 부여해야 한다. (근거 4)

cbctl 유틸리티를 사용하면 시계 상태와 오차 범위를 검사하거나, 동기화될 때까지 대기하거나, 데몬의 시간 소스 상태를 확인할 수 있다. (근거 22)

## 검토용 근거 (공개 전 삭제)

1. ClockBound 데몬은 로컬 PTP 하드웨어 시계(PHC) 장치나 NTP 소스에 접근하여 시스템 시계를 동기화한다.
   - "The ClockBound daemon clockbound keeps the system clock synchronized by accessing local PTP Hardware Clock (PHC) device or NTP sources, and offers extra information over a shared memory segment." — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
2. 유지보수 이벤트 동안 VM 게스트는 시계 중단을 경험할 수 있으며, 기반이 되는 시계 하드웨어가 변경될 수 있다.
   - "During maintenance events, VM guests may experience a clock disruption and it is possible that the underlying clock hardware is changed." — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
3. VMClock은 ClockBound와 같은 사용자 공간 애플리케이션이 시계 중단을 인지하고 적절한 조치를 취할 수 있게 한다.
   - "The VMClock allows us to address this problem by providing a mechanism for user-space applications such as ClockBound to be aware of clock disruptions, and take appropriate actions to ensure correctness for applications that depend on clock accuracy." — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
4. ClockBound가 /dev/vmclock0를 사용하기 위해 필요한 경우 해당 파일에 읽기 권한을 부여해야 한다.
   - "VMClock at path /dev/vmclock0 may not have the read permissions needed by ClockBound. Run the following command to add read permissions. sudo chmod a+r /dev/vmclock0" — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
5. 비-Amazon Linux 배포판에서는 ENA Linux 드라이버를 설치하고 PHC 지원이 활성화되도록 구성해야 한다.
   - "On non-Amazon Linux distributions, the ENA Linux driver will need to be installed and configured with support for the PHC enabled" — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
6. ClockBound는 하드웨어 발진기 카운터를 사용하여 로컬 시계 드리프트를 측정함으로써 현재 시간을 계산한다.
   - "The Clock Sync Algorithm uses a feed-forward synchronization algorithm to calculate the current time. It does this by using hardware oscillator counters to measure the local clock drift." — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
7. ClockBound의 PHC 지원은 ENA 드라이버에서 활성화된 PHC 지원으로 제한된다.
   - "NOTE: clockbound PHC support is limited to the PHC enabled from the ENA driver." — https://github.com/aws/clock-bound/blob/main/docs/clockbound-daemon.md
8. 시계 오차 범위(CEB)는 로컬 시계와 기준 시간(UTC) 사이의 최대 차이를 나타내는 시계 정확도 측정 지표이다.
   - "The Clock Error Bound (CEB) is a measure of clock accuracy. It is defined against reference time (UTC) and represents the maximum difference between the local clock on your computer and that reference time." — https://aws.github.io/clock-bound/docs/concepts
9. 시계 오차 범위는 기준 시계로부터 컴퓨터까지의 경로에서 누적된 모든 오차를 포함하는 최악의 경우를 보고한다.
   - "Instead it reports the worst case: every source of error accumulated along the path from the reference clock to your computer." — https://aws.github.io/clock-bound/docs/concepts
10. 불확실성 창(window of uncertainty)은 데몬이 보고한 시간에 시계 오차 범위를 더하거나 뺀 값으로 정의된다.
   - "The window is simply the time reported by the daemon, plus or minus the clock error bound." — https://aws.github.io/clock-bound/docs/concepts
11. 두 노드의 불확실성 창이 겹치지 않으면 시간 순서가 확실하지만, 겹칠 경우 애플리케이션은 순서를 가정해서는 안 된다.
   - "When two nodes' windows do not overlap, their order is certain; when they do, an application knows it must not assume an order." — https://aws.github.io/clock-bound/docs/concepts
12. 시계 상태가 'Synchronized(1)' 또는 'FreeRunning(2)'인 경우에만 오차 범위가 포함된 타임스탬프를 신뢰할 수 있다.
   - "1 — Synchronized : the clock is kept accurate by the synchronization daemon. Error-bounded timestamps can be trusted . 2 — FreeRunning : the clock is free running and not being updated by the synchronization daemon. Error-bounded timestamps can be trusted ." — https://aws.github.io/clock-bound/docs/concepts
13. 가상 머신에서는 유지보수 이벤트로 인해 시계가 중단되거나 하드웨어가 변경되어 시간 동기화 소프트웨어의 가정이 위반될 수 있다.
   - "On virtual machines, maintenance events can disrupt the clock — and the underlying clock hardware may even change — violating assumptions made by time-synchronization software." — https://aws.github.io/clock-bound/docs/concepts
14. ClockBound는 VMClock을 읽어 이러한 중단 상황을 감지하고 시계 상태에 반영함으로써 애플리케이션이 신뢰할 수 없는 시간에 따라 행동하는 것을 방지한다.
   - "ClockBound reads the VMClock (a vDSO-style clock exposed to guests at /dev/vmclock0 ) to detect these disruptions and reflect them in the clock status, so applications avoid acting on untrustworthy time." — https://aws.github.io/clock-bound/docs/concepts
15. ClockBound 데몬은 로컬 PTP 하드웨어 시계(PHC) 또는 NTP 소스를 읽어 시스템 시계를 동기화하고, 시계 상태와 시간 및 오차 범위를 공유 메모리 세그먼트에 주기적으로 기록합니다.
   - "The clockbound daemon keeps the system clock synchronized by reading from a local PTP Hardware Clock (PHC) device or NTP sources, and periodically writes the clock status, time and clock error bound to a shared-memory segment." — https://aws.github.io/clock-bound/docs/daemon
16. ClockBound 데몬은 별도의 설정 없이도 실행 가능하며 환경 내에서 사용 가능한 참조 시간 소스를 자동으로 수집합니다.
   - "It is batteries-included: it runs with zero configuration and automatically gathers the reference time sources available in its environment." — https://aws.github.io/clock-bound/docs/daemon
17. 데몬의 아키텍처는 IO, 시계 동기화 알고리즘, 시계 상태라는 세 가지 주요 구성 요소로 이루어져 있습니다.
   - "The daemon has three major architectural components: IO : reads from NTP sources, the PHC, and the VMClock.  Clock Sync Algorithm : a feed-forward algorithm that uses hardware oscillator counters to measure local clock drift and compares them against reference timestamps.  Clock State : writes the time and clock error bound into the shared-memory regions and disciplines the system clock." — https://aws.github.io/clock-bound/docs/daemon
18. 시계 동기화 알고리즘은 하드웨어 발진기 카운터를 사용하여 로컬 시계 드리프트를 측정하고 이를 참조 타임스탬프와 비교하는 피드포워드 알고리즘입니다.
   - "Clock Sync Algorithm : a feed-forward algorithm that uses hardware oscillator counters to measure local clock drift and compares them against reference timestamps." — https://aws.github.io/clock-bound/docs/daemon
19. NTP를 사용할 경우 데몬은 Amazon Time Sync Service와 time.aws.com을 읽도록 자동으로 구성됩니다.
   - "The daemon automatically configures itself to read from the Amazon Time Sync Service (link-local 169.254.169.123:123 ) and time.aws.com via NTP." — https://aws.github.io/clock-bound/docs/daemon
20. PHC 지원은 EC2의 ENA 드라이버에 의해 노출되는 PHC로 제한됩니다.
   - "PHC support is limited to the PHC exposed by the ENA driver on EC2." — https://aws.github.io/clock-bound/docs/daemon
21. 데몬은 /dev/vmclock0를 사용할 수 있는 경우 이를 통해 시계 중단(clock disruptions)을 통지받습니다.
   - "If /dev/vmclock0 is available, the daemon uses it to be informed of clock disruptions." — https://aws.github.io/clock-bound/docs/daemon
22. cbctl 유틸리티를 사용하면 시계 상태와 오차 범위를 검사하거나 동기화될 때까지 대기할 수 있습니다.
   - "Use cbctl status to inspect the clock status and error bound, cbctl waitsync to block until the clock is synchronized, and cbctl sources to view the state of the daemon's time sources." — https://aws.github.io/clock-bound/docs/daemon
23. ClockBound은 Amazon EC2 Linux 인스턴스의 시계 정확도를 측정하여 특정 타임스탬프가 인스턴스의 현재 시계 기준으로 과거인지 미래인지 확인할 수 있게 해줍니다.
   - "ClockBound measures the clock accuracy of your EC2 instance, and allows you to check if a given timestamp is in the past or future with respect to your instance's current clock." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
24. ClockBound은 오픈 소스 데몬이자 라이브러리입니다.
   - "ClockBound is an open source daemon and library." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
25. ClockBound은 Linux 인스턴스에서만 지원됩니다.
   - "ClockBound is only supported for Linux instances." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
26. PTP 하드웨어 시계에 직접 연결하여 사용하는 경우, chrony와 같은 시간 데몬은 시계 오차 범위를 과소평가할 수 있습니다.
   - "If you're using the direct PTP connection to the PTP hardware clock, your time daemon, such as chrony, will underestimate the clock error bound." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
27. PTP 하드웨어 시계는 NTP와 달리 chrony에 정확한 오차 범위 정보를 전달하지 않습니다.
   - "This is because a PTP hardware clock does not pass the correct error bound information to chrony, the way that NTP does." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
28. Nitro System은 PTP 하드웨어 시계의 오차 범위를 계산하여 ENA 드라이버 sysfs 파일 시스템을 통해 EC2 인스턴스에서 사용할 수 있게 합니다.
   - "To measure the full error bound, the Nitro System calculates the error bound of the PTP hardware clock, and makes it available to your EC2 instance over the ENA driver sysfs filesystem." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
29. PTP 하드웨어 시계의 오차 범위는 나노초 단위의 값으로 직접 읽을 수 있습니다.
   - "You can read this directly as a value, in nanoseconds." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
30. 직접 PTP 연결을 사용할 때 특정 시점의 정확한 시계 오차 범위를 계산하려면 chrony나 ClockBound의 오차 범위를 더해야 합니다.
   - "To calculate the correct clock error bound at a specific point in time when using the direct PTP connection to the PTP hardware clock, you must add the clock error bound from chrony or ClockBound at the time that chrony polls the PTP hardware clock." — https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/compare-timestamps-with-clockbound.html
