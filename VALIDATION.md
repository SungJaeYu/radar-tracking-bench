# Radar Tracking Bench · Board validation records

[Project overview](README.md) · [한국어](VALIDATION.ko.md)

Run all commands from the repository root. The original V1 load test and the later release validation used separate traces. Compare counts only within the same run.

## Board results

V1 was completed on **November 19, 2026**. These are recorded observations from separate runs. Linked reports are in Korean and include configuration, source revisions, and raw CSV/JSON or console records.

| Test | Recorded result | Evidence |
| --- | --- | --- |
| 30-minute load | Target 50 Hz measurements + 1 Hz STATUS; actual 49.994 Hz. **89,990 measurements, all matched with responses** | [Load run](docs/history/hardware-test-2026-11-19-performance.md) |
| PC round-trip latency | **p99 8.049 ms; maximum 34.894 ms** in that load run | [Timing definitions](docs/performance-monitoring.md) |
| Board processing interval | RX frame completion to TX queue submission: observed maximum **1 ms**, zero over the 20 ms budget | [Load run](docs/history/hardware-test-2026-11-19-performance.md) |
| Noise sweep | **100 runs** across noise levels and seeds, with response-integrity checks and RMSE/gate-rejection measurements | [Noise and spike results](docs/history/hardware-test-2026-11-19-noise-spike.md) |
| Spike recovery | **49/49 cases passed**, covering single and five-consecutive range/angle spikes | [Noise and spike results](docs/history/hardware-test-2026-11-19-noise-spike.md) |
| Error recovery | CRC/partial frames, RX/TX wire disconnection, forced DRAIN ring overflow, and RX/TX queue saturation | [Verification history](docs/verification-history.md) |

The load run used a stationary target, zero noise, `perf.conf` with DRAIN recovery, and USART6 at 115200 baud/8N1. PC round-trip timing includes USB, UART, board processing, and host waiting. The board interval ends at TX queue submission, before UART transmission completes.

Host RTT diagnostic limits remain p99 ≤20 ms and maximum ≤100 ms; exceeding them does not fail STM32 qualification or block release. The original load run failed its then-current host send-spacing criterion at 137.581 ms, and an earlier run recorded a maximum RTT of 164.128 ms. Those original verdicts are preserved. Current `passed` reflects board/delivery/evidence qualification at the observed load; full-duration, no-skipped-slot 50 Hz qualification is separate. See [V1 acceptance and measurement limits](docs/roadmap.md#v1-acceptance).

For the noise sweep, each of 10 conditions used 10 seeds with firmware tuning fixed. At 8 m range-noise standard deviation, the mean of per-seed RMSE values fell from **8.2528 m to 3.0805 m**. This is an observed accuracy result, not a separate accuracy pass threshold. Across the 100 noise and 49 spike sessions, all **17,880 measurements** had matching responses. These sessions used 10 Hz synthetic sensor time and actual send rates of 9.260–9.626 Hz; they are separate from the 50 Hz load run.

## v1.1.0 motion scenario

The PC motion generator adds exact constant-turn arcs and a segmented `straight_turn_straight` scenario: eastbound for 10 s, a 90° right turn at 200 m/s and 30° bank (about 55.49 s), then southbound for 10 s. Existing scenarios remain available. The v1.1.0 firmware used range/azimuth CV filters; Cartesian CV-EKF and CT-EKF were added in v1.2.0. Their comparisons are recorded separately in the estimator reports.

```bash
python -m pc_sim simulate --scenario straight_turn_straight --duration 80
```

Without `--port`, this prints frames. The scenario ends at about 75.49 s; the default 60 s duration would truncate it. `run_sim` sends measurements but does not collect reports. That v1.1.0 GUI used fixed-azimuth inputs. Current development adds `Tests → Turn + noise` and `python -m pc_sim turn-noise` for saved turn inputs and report collection. The standard `evaluate` command retains fixed-azimuth scenarios.

The November 23 STM32 turn run matched all **755 measurements**, with **757 reports** including two reset events, no rejected measurements or lost tracks. Position RMSE was **4.5134 m overall** and **1.3960 m during the turn**, excluding the first 2 s. These are observations for this run, without an accuracy acceptance threshold. [Conditions and raw evidence](docs/history/hardware-test-2026-11-23-v1.1.0.md).

## Earlier releases and board comparisons

V1.2.0 adds build-time polar CV KF / Cartesian CV-EKF / CT-EKF selection, reusable measurement inputs, and 20 PC truth presets covering straight, turning, S-turn, acceleration/deceleration, and turn-rate-ramp motion. It includes a paired 80-condition STM32 comparison; the single-seed limits and build provenance are in the [release record](docs/release-v1.2.0.md). [Estimator setup](docs/estimator-tuning.md) · [Maneuver model and validation](docs/test-results/maneuver-models-2026-11-25/README.md).

The expanded STM32 grid compares the three estimators on the same 80 maneuver/noise inputs (seed 6). CV-EKF had the lowest pooled position RMSE (29.27 m); polar KF had the lowest observed estimator time (about 62 µs per predict/correct pair); CT-EKF performed poorly on acceleration/deceleration in this grid. All 55,000 measurements per estimator were matched with zero gate rejections or LOST transitions. This single-seed result is conditional, not a general ranking. [Conditions, figures and provenance](docs/analysis/maneuver-grid-20261126/README.md).

Initial paired board comparison: all 3,020 inputs matched. With the current tuning, Cartesian CV-EKF had smaller pre-turn straight error but larger turn error than polar CV KF. [Results, raw data, and four figures](docs/history/hardware-test-2026-11-24-kf-ekf.md).

The follow-up adds configurable EKF acceleration variance and a same-input host Q sweep. Default 100 is preserved. The candidates now have 336 host runs and 46 STM32 runs, including initially receding noisy turns; all 34,730 board inputs matched and normal KF was restored. [Independent-seed and board results](docs/test-results/ekf-q-board-2026-11-24/README.md). [Q comparison table and figures](docs/test-results/ekf-q-2026-11-24/README.md).

CT-EKF is implemented with a five-state constant-turn model and an owned 5×5 covariance. Its fixed-turn host comparison covers 84 saved inputs × three filters (252 runs); all had full valid coverage, no gate rejections, and no LOST states. CT parameters were selected on seed 42 and frozen before evaluating independent seeds. The 18-run STM32 comparison matched all 13,590 inputs with no gate rejections, LOST states, or STATUS errors; normal KF was restored. These are fixed-turn results, not evidence for the later expanded maneuver presets. [CT model, tuning, and comparison](docs/test-results/ct-ekf-2026-11-24/README.md).

**Release validation:** the 30-minute run matched all 89,057 delivered measurements and passed board, delivery and evidence checks. The final sender fix also passed a 60-second board check with all 2,993 valid inputs matched and zero board errors. Host RTT and unsent PC slots do not gate this STM32 release; the complete requested 50 Hz profile remains unqualified. [Release scope and evidence](docs/release-v1.1.0.md) · [PC sender follow-up](https://github.com/SungJaeYu/radar-tracking-bench/issues/8).

## Estimator execution timing (2026-11-22)

The `perf.conf` build aggregates predict/correct timer cycles separately and reports sample count and minimum/mean/maximum nanoseconds every five seconds. Aggregates are cumulative since boot; empty aggregates report `status=no_samples`. Host tests, firmware builds, and a 10-second STM32 smoke run validate the output path; these are not WCET or long-duration performance guarantees. See the [measurement contract](docs/performance-monitoring.md) for boundaries and limitations.

The [2026-11-22 log-format regression](docs/history/hardware-test-2026-11-22-logging.md) covers structured console logs and GUI/PC compatibility.
