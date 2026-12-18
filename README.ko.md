# radar-tracking-bench

<a id="radar-track-fcc-hil"></a>

[English](README.md) | **한국어**

**STM32 · Zephyr 기반 단일표적 레이더 추적 · [최신 릴리스 v1.2.1](https://github.com/SungJaeYu/radar-tracking-bench/releases/tag/v1.2.1)**

실보드 연동 시험(HIL) 환경에서 동작하는 C 펌웨어를 직접 설계·구현했습니다. PC는 합성 거리·방위각 측정값을 UART로 보내고, STM32는 표적 위치를 추정해 PC로 반환합니다. PC는 그 결과를 정답 궤적과 비교합니다. 펌웨어는 인터럽트 기반 수신, 프레임 검증, 표적 추적, 통신 오류 복구를 담당합니다.

**v1.2.1 실보드 결과.** STM32F746G-DISCO에서 동일한 측정값 755개로 8회 비교했습니다. 고정 크기 행렬 연산을 최적화해 MCU 예측·보정 평균 시간을 **CV-EKF 47.18%**(701 → 370 µs), **CT-EKF 30.66%**(1,225 → 849 µs) 줄였습니다. 각 추정기의 변경 전후 UART 응답은 바이트 단위로 일치했습니다. [실보드 비교 조건과 결과](docs/analysis/ekf-timing-20261126/README.md)

[시작하기](#시작하기) · [시스템 구성](#시스템-구성) · [검증 결과](#검증-결과) · [문서 목차](docs/README.md) · [실보드 시험 기록](VALIDATION.ko.md)

![합성 정답과 측정값을 표시하는 Radar Tracking Bench v1.2.1 GUI](docs/images/radar-v121-gui-preview.png)

*v1.2.1 GUI의 보드 없는 미리보기 화면입니다.*

## 시작하기

기준 환경은 **STM32F746G-DISCO · Zephyr 4.2 · Zephyr SDK 0.17.2**입니다.
보드 연결과 펌웨어 빌드·플래시는 [보드 시작 안내](docs/board-bringup.md)를 따릅니다.

PC 도구는 저장소 루트에서 실행합니다. 아래는 Python 가상 환경을 새로 만드는 예입니다.
GUI의 미리보기 모드는 보드 없이 실행할 수 있습니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r pc_sim/requirements-gui.txt
python -m pc_sim gui
```

`Connection`에서 `Preview · no board`를 선택하고 `Connect preview`, `Start` 순으로 누르면 UART 연결 없이 합성 궤적을 볼 수 있습니다.

- [GUI 사용법](pc_sim/GUI.md): 미리보기, 보드 연결, 측정·추정 그래프, 상태 조회
- [CLI·평가 도구](pc_sim/README.md): 측정 송신, CSV 수집, 잡음·이상치 시험
- [자동 테스트](docs/test-cases.md): Python 및 C host 테스트 실행 방법과 범위

## 시스템 구성

![PC와 STM32 사이의 측정 입력·추정 결과·진단 콘솔 연결](docs/images/system-overview.png)

PC는 추적 전 센서 측정을 모사합니다. **예측·게이팅·칼만 필터·트랙 상태 관리는 펌웨어가 담당**하며, PC의 정답 데이터는 결과 비교에만 사용합니다.

| 구성 | 주요 기능 |
|---|---|
| 펌웨어 | UART ISR·링버퍼, RX/처리/TX 스레드, CRC-16, polar CV KF / Cartesian CV-EKF / CT-EKF 빌드 선택, 트랙 생성·유지·소실 |
| 오류 처리 | 부분 프레임·무수신 timeout, overflow 복구, 오래된 측정 폐기, 누적 오류 통계 |
| PC 도구 | GUI·CLI, 측정·잡음·이상치 생성, STATUS/TRACK 수신, CSV 기록·정량 평가 |

![PC 측정 생성부터 보드 추적 결과 수신·기록까지](docs/images/pc-board-flow.png)

![UART ISR·링버퍼·RX·처리·TX 스레드의 연결](docs/images/firmware-flow.png)

UART ISR은 바이트를 링버퍼에 저장하고 RX 스레드를 깨웁니다. RX 스레드는 프레임을 검증하고 보드 수신 완료 시각과 함께 처리 큐에 복사합니다. 처리 스레드는 트랙·무수신 감시·보고 순번을 관리하고, 보고를 TX 큐에 복사합니다. 별도 TX 스레드가 UART로 송신합니다.

[스레드·큐 규격](docs/requirements-traceability.md#spec-exec) · [PC와 보드의 책임](docs/system-roles.md) · [측정 시간 기준](docs/performance-monitoring.md)

<a id="gui-미리보기"></a>

## GUI 사용 모드

상단의 **보드 없는 미리보기 모드**는 합성 정답과 측정값을 표시합니다. 아래는 v1.1.0 실보드 시험에서 STM32 추정값을 표시한 화면입니다.
[GUI 사용법·TRACK 화면](pc_sim/GUI.md) · [v1.1.0 실보드 시험 기록](docs/history/hardware-test-2026-11-23-v1.1.0.md)

## 검증 결과

| 확인한 내용 | 결과와 조건 | 근거 |
| --- | --- | --- |
| 추정기별 위치 오차 | 잡음 시드 하나로 80개 조건을 비교했을 때 CV-EKF의 전체 위치 RMSE가 29.27 m로 가장 작았습니다. | [기동별 결과](docs/analysis/maneuver-grid-20261126/README.md) |
| 최적화 전후 출력 | 두 EKF 각각 입력 755개에 대한 UART 응답이 변경 전후 바이트 단위로 일치했습니다. 시간은 MCU 예측·보정 구간만 측정했습니다. | [측정 방법](docs/analysis/ekf-timing-20261126/README.md) |
| PC 왕복 지연 | V1의 무잡음 정지 표적 시험에서 측정값 89,990개 모두에 응답이 도착했습니다. USB·UART·호스트 대기를 포함한 왕복 시간의 99백분위수는 8.049 ms였습니다. | [부하 및 복구 시험](VALIDATION.ko.md#검증-결과) |

[선회 시나리오와 버전별 실보드 비교](VALIDATION.ko.md) · [상세 실행 절차와 호스트 테스트](README.md#firmware-and-host-tests)

## 추정기 선택과 선회 잡음 평가

기본 펌웨어는 polar CV KF이며, 별도 빌드 디렉터리에 `ekf.conf`를 적용하면 Cartesian CV-EKF, `ekf_ct.conf`를 적용하면 CT-EKF를 선택합니다. 추정기 선택은 빌드 시 이루어지며 GUI에서 실행 중 플래시된 필터를 변경하지 않습니다. [빌드 명령·Q/R/초기 P](docs/estimator-tuning.md).

```bash
python -m pc_sim turn-noise --port PORT --noise 10 --azimuth-noise 0.01
```

잡음 인자는 각각 거리(m)·방위각(rad)의 표준편차입니다. GUI `Tests → Turn + noise`도 같은 실행기를 사용합니다. `--input`으로 저장 입력을 그대로 재사용할 수 있습니다. [입력 생성·검증](docs/prepared-input.md).

## V1 범위

<a id="portfolio-v1"></a>

<a id="v1-acceptance"></a>

**단일표적 결과 왕복·정량 평가·주요 오류 복구·시간/자원 관측까지 완료했습니다.**
다중표적·BIT·Lock On은 후속 확장입니다. 실제 RF 신호처리와 실운용 인증은 프로젝트 범위에 포함하지 않습니다.
[완료 범위와 후속 과제](docs/roadmap.md)를 참고하세요.

문서는 [사용·설계·검증·개발 기록](docs/README.md)으로 나누어 안내합니다. 날짜별 시험 기록에는 당시 버전·설정·한계를 보존합니다.

## 개발 방식

문제 정의·구조·검증 기준과 STM32/Zephyr 펌웨어는 직접 설계·작성했습니다.
PC 시뮬레이터와 GUI 구현에는 AI 코딩 에이전트를 활용했습니다.
모든 입력은 합성 측정 데이터이며 실제 군 운용 데이터나 내부 시스템 정보를 사용하지 않습니다.

[프로젝트 보드](https://github.com/users/SungJaeYu/projects/1) · [할 일 이슈](https://github.com/SungJaeYu/radar-tracking-bench/issues) · [GUI 무음 시연·분석](docs/analysis/2026-11-23/README.md)

이전 이름: `radar-track-fcc-hil`.
