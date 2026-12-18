# radar-tracking-bench

<a id="radar-track-fcc-hil"></a>

**English** | [한국어](README.ko.md)

**Single-target radar tracking on STM32 and Zephyr · [Latest release v1.2.1](https://github.com/SungJaeYu/radar-tracking-bench/releases/tag/v1.2.1)**

I designed and wrote the C firmware for this hardware-in-the-loop (HIL) testbed. A PC sends synthetic range and azimuth measurements over UART. The STM32 estimates the target's position and returns it to the PC for comparison with ground truth. The firmware handles interrupt-driven reception, frame validation, tracking, and recovery from communication faults.

**v1.2.1 board result.** In eight runs on an STM32F746G-DISCO using the same 755 measurements, fixed-size matrix operations reduced mean MCU prediction plus correction time by **47.18% for CV-EKF** (701 → 370 µs) and **30.66% for CT-EKF** (1,225 → 849 µs). Within each estimator, the UART responses matched byte for byte before and after the change. [Timing report and test conditions](docs/analysis/ekf-timing-20261126/README.md)

[System overview](#system-overview) · [Board results](#board-results) · [Quick start](#quick-start) · [Scope](#scope-and-follow-up-work) · [Validation archive](VALIDATION.md)

![Radar Tracking Bench v1.2.1 GUI showing synthetic ground truth and measurements](docs/images/radar-v121-gui-preview.png)

*v1.2.1 GUI in no-board preview mode.*

<a id="시작하기"></a>

## Quick start

### Explore without a board

From the repository root, on a desktop with Python and a supported Qt environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r pc_sim/requirements-gui.txt
python -m pc_sim gui
```

In `Connection`, keep `Preview · no board`, click `Connect preview`, then `Start`. No UART port is opened. [Detailed GUI guide — Korean](pc_sim/GUI.md).

To inspect the noise and spike plans without a board or output files:

```bash
python -m pc_sim noise-sweep --dry-run
python -m pc_sim spike-sweep --dry-run
```

[Build and flash on STM32](#run-on-stm32) · [Check the host tools](#run-host-checks)

<a id="시스템-구성"></a>

## System overview

![PC measurement generation, STM32 tracking, result return, and a separate diagnostic console](docs/images/system-overview.en.png)

The firmware owns prediction, gating, Kalman updates, and track lifecycle management. Ground truth stays on the PC for evaluation; target IDs from the scenario are not sent to the board.

| Component | Implementation |
| --- | --- |
| Firmware | C, Zephyr RTOS, UART ISR and ring buffer, RX/handler/TX threads, bounded copying queues |
| Tracker | Build-time choice of polar CV KF, Cartesian CV-EKF, or CT-EKF; shared fixed gates and track acquisition/coasting/loss |
| Protocol and recovery | CRC-16, length validation, partial-frame and measurement timeouts, overflow recovery, stale-input rejection |
| PC tools | Python CLI and PySide6/pyqtgraph GUI, synthetic measurements, noise/outlier injection, TRACK/STATUS decoding, CSV recording and evaluation |

![PC measurement generation, UART exchange, board tracking, report decoding, and CSV evaluation](docs/images/pc-board-flow.en.png)

![Firmware flow through the UART ISR, RX thread, handler, and TX thread](docs/images/firmware-flow.en.png)

The UART ISR stores bytes in the RX ring and signals the RX thread. The RX thread validates frames and copies them into the handler queue together with their board receive time. The handler owns tracking state, the measurement watchdog, and report sequencing. It copies reports into the TX queue for a separate thread to send over UART.

Sensor time drives filter prediction and aligns estimates with ground truth. Board uptime drives queue age and the measurement watchdog. The PC monotonic clock measures round-trip latency. [Thread and queue contract (Korean)](docs/requirements-traceability.md#spec-exec) · [Wire format (Korean)](docs/requirements-traceability.md#spec-wire) · [Timing contract (Korean)](docs/performance-monitoring.md).

<a id="gui-미리보기"></a>

## English GUI

The GUI now uses English controls and compares PC ground truth and measurements with estimates decoded from the board's binary TRACK_REPORT. The separate no-board preview mode generates truth and measurements only; it does not simulate board estimates. [v1.1.0 board test record](docs/history/hardware-test-2026-11-23-v1.1.0.md) · [GUI guide — Korean](pc_sim/GUI.md).

![v1.1.0 GUI showing tracking estimates returned by the STM32](docs/images/radar-gui-board.png)

*v1.1.0 GUI during an STM32 board test.*

<a id="검증-결과"></a>

## Board results

| Question | Observation | Evidence |
| --- | --- | --- |
| Which tracker had the lowest position error? | CV-EKF recorded 29.27 m pooled RMSE across 80 conditions with one noise seed. | [Maneuver grid](docs/analysis/maneuver-grid-20261126/README.md) |
| Did optimization change the output? | Both EKFs preserved their own UART responses on all 755 inputs. The time reductions above cover MCU prediction and correction only. | [Timing study](docs/analysis/ekf-timing-20261126/README.md) |
| How long did a round trip take? | In the V1 stationary, zero-noise run, 89,990 measurements had matching responses. PC round-trip latency included USB, UART and host delays. The 99th percentile was 8.049 ms. | [Load test and recovery checks](VALIDATION.md#board-results) |

[Turn scenario](VALIDATION.md#v110-motion-scenario) · [Release comparisons](VALIDATION.md#earlier-releases-and-board-comparisons) · [Timing instrumentation](VALIDATION.md#estimator-execution-timing-2026-11-22)

## Firmware and host tests

### Run on STM32

Reference environment: **STM32F746G-DISCO, Zephyr 4.2, Zephyr SDK 0.17.2**. Use a configured Zephyr workspace and its Python environment for firmware builds.

The data link is **USART6, 115200 baud, 8N1, no flow control**:

| 3.3 V USB-UART adapter | STM32 connection |
| --- | --- |
| TXD | PC7 / USART6_RX |
| RXD | PC6 / USART6_TX |
| GND | GND |
| VCC / 5V / 3V3 | Leave unconnected; power the board and adapter through their own USB connections |

ST-Link USB is the separate flash/debug-console connection. Replace the repository path below with your checkout location:

```bash
source ~/zephyrproject/.venv/bin/activate
cd ~/zephyrproject
west build -d /path/to/radar-tracking-bench/build -b stm32f746g_disco /path/to/radar-tracking-bench/fcc_app
west flash -d /path/to/radar-tracking-bench/build --runner openocd
```

Return to the repository root and use the PC environment prepared above. Close the GUI and any other program using the data port before running the CLI. Replace `/dev/ttyUSB0` with the actual adapter port; macOS commonly uses `/dev/cu.usbserial...`.

```bash
python -m pc_sim status --port /dev/ttyUSB0 --timeout 2
python -m pc_sim evaluate run --port /dev/ttyUSB0 --scenario noisy
```

The evaluator sends measurements and collects board reports for CSV/RMSE evaluation. [Wiring and board setup — Korean](docs/board-bringup.md) · [CLI options and recording — Korean](pc_sim/README.md).

### Select the estimator and run a turn evaluation

The default firmware uses the polar CV KF. Add `-DEXTRA_CONF_FILE=ekf.conf` when configuring a separate `build_ekf` directory for Cartesian CV-EKF, or `-DEXTRA_CONF_FILE=ekf_ct.conf` with a separate `build_ct` directory for CT-EKF, then flash that build. The GUI cannot switch firmware algorithms at runtime. [Build commands and Q/R/P semantics](docs/estimator-tuning.md).

```bash
python -m pc_sim turn-noise --port /dev/ttyUSB0 --noise 10 --azimuth-noise 0.01
```

The noise options are standard deviations in metres and radians. GUI `Tests → Turn + noise` uses the same evaluator. Saved inputs can be reused with `--input`; see [input generation and validation](docs/prepared-input.md).

### Run host checks

From the repository root, using the PC environment above:

```bash
python -m pip install pytest
QT_QPA_PLATFORM=offscreen python -m pytest
```

Standalone C tests use CMake, Ninja, and a host C compiler. For example:

```bash
cmake -G Ninja -S fcc_app/tests/test_tracking -B /tmp/radar-track-tests -DTRACK_TEST_HOST=ON
cmake --build /tmp/radar-track-tests
ctest --test-dir /tmp/radar-track-tests --output-on-failure
```

Python and host C checks are separate from firmware builds and physical-board HIL runs. [Full test commands and coverage — Korean](docs/test-cases.md).

<a id="portfolio-v1"></a>
<a id="v1-acceptance"></a>
<a id="v1-범위"></a>

## Scope and follow-up work

V1 covers single-target measurement-to-result communication, quantitative tracking evaluation, major error recovery, and timing/resource observations. [V1 scope and verification (Korean)](docs/roadmap.md#v1-acceptance).

Cartesian CV-EKF and CT-EKF are implemented. The fixed-turn CT comparison and the expanded 80-condition maneuver/noise STM32 comparison are complete; the expanded grid uses one seed, and expanded-scenario GUI evaluation presets remain on issue #10. IMM, multi-target association, BIT/Lock On, and UART hardware-error diagnostics are separate follow-up work. RF processing, ADC/IQ/FFT, and operational certification are outside this project. [Project scope and roadmap — Korean](docs/roadmap.md).

<a id="개발-방식"></a>

## Authorship

I defined the problem, architecture, and validation criteria, and wrote the STM32/Zephyr firmware. I used AI coding tools for the PC simulator, GUI, and test-support implementation. All measurements are synthetic; no operational military data or internal system information is used.

[한국어 README](README.ko.md) · [Full documentation index — Korean](docs/README.md)

[Project board](https://github.com/users/SungJaeYu/projects/1) · [Open issues](https://github.com/SungJaeYu/radar-tracking-bench/issues) · [Silent GUI replay and analysis](docs/analysis/2026-11-23/README.md)

Previously named `radar-track-fcc-hil`.
