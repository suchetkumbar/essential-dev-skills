---
name: edge-robotics-and-hardware-bridge
description: "Embedded systems, robotics control-loop, and hardware-to-software bridge engineering system for ROS 2, C++/Rust firmware, Python edge nodes, Arduino/ESP32, Raspberry Pi, and USB/UART/CAN/UDP telemetry pipelines. Eliminates blocking I/O inside real-time control loops, runaway actuators on communication loss, wall-clock timestamp drift, corrupted binary serial frames, heap-fragmentation stalls, and unsafe coordinate-frame transforms. Use whenever writing firmware, ROS 2 nodes, sensor-fusion pipelines, motor controllers, serial/USB/CAN parsers, or hardware-to-dashboard telemetry bridges—even if the user does not name the skill."
---

# Edge Robotics & Hardware Bridge (Deterministic Control & Telemetry System)

This skill eliminates silent hardware failures, timing jitter, and unsafe actuation in robotics and embedded applications by enforcing **hard real-time loop separation**, **watchdog fail-safes**, **monotonic time synchronization**, and **CRC-verified binary framing**.

- **Zero runtime bloat:** Apply patterns directly using native platform primitives (`ROS 2` executors/QoS, `termios`/serial drivers, `std::chrono::steady_clock`, fixed-size ring buffers, `struct`/zero-copy parsers) without heavy middleware layers on constrained edge compute.
- **Complete hardware/control spec:** Exact real-time scheduling rules, watchdog state machines, wire-protocol framing standards, and sensor-frame discipline live in [Operations Reference](#operations-reference) and [Edge Robotics & Hardware Safety Matrix](#edge-robotics--hardware-safety-matrix).

## Workflow

1. **Separate hard real-time control from non-real-time I/O first.**
   - Partition the system into two strict execution domains: the **Control Domain** (motor PID, actuator commands, sensor sampling, safety interlocks) running on a fixed-rate timer with zero dynamic allocations, and the **Supervisory/Telemetry Domain** (SLAM visualization, WebSocket/MQTT dashboards, disk logging, AI inference) connected via bounded lock-free queues.
2. **Define hardware fail-safe states and watchdog timeouts.**
   - Establish an explicit safe state for every actuator (`zero velocity`, `brake engaged`, `relay open`, `neutral PWM`) and enforce a command watchdog (`50–200ms` timeout) that forces the actuator into that safe state automatically whenever heartbeats stop or link loss occurs.
3. **Lock down wire-protocol framing, byte order, and monotonic clocks.**
   - Wrap all UART/USB/RS-485/UDP binary packets with explicit sync headers, payload length, fixed endianness (little-endian standard), sequence numbers, and CRC-16/CRC-32 checksums.
   - Stamp every sensor reading and control tick using a **monotonic steady clock**—never wall-clock system time (`UTC` / `NTP`-adjustable).
4. **Validate coordinate frames, saturation limits, and run the Delivery Gate Checklist.**
   - Enforce explicit SI units, REP-103 coordinate frames (`base_link`, `odom`, `map`), actuator rate/amplitude clamping, and verify every item in [Delivery Gate Checklist](#delivery-gate-checklist-run-before-reporting) before reporting.

## Mandatory Guardrails

- **Never block the real-time control loop with I/O or heap allocation:** Calling `printf`/disk logging, network sockets, `malloc`/`new`, or unbounded mutexes inside a motor/sensor control tick introduces jitter and missed deadlines.
- **Never drive actuators without a dead-man command watchdog:** If a ROS 2 node crashes, a Wi-Fi link drops, or a serial cable disconnects, motors must *never* hold their last commanded velocity indefinitely.
- **Never use wall-clock time (`system_clock` / `time.time()`) for `dt` or sensor fusion:** NTP jumps or DST changes produce negative or massive `dt` spikes that destabilize PID integrals and EKF covariances; always use monotonic steady clocks.
- **Never parse raw serial/UART streams by fixed `read()` chunk size:** Stream transports split and coalesce bytes arbitrarily; always use a byte-by-byte framing state machine validated by CRC before acting on any command.

---

## Operations Reference

### A. Real-Time Loop Separation & Memory Discipline

1. **Deterministic Control Loop Architecture:**
   - Run PID/MPC/kinematic loops on a fixed-rate periodic timer (`100Hz–1kHz` on MCUs; `20–100Hz` on Linux SBCs) using pre-allocated static arrays and bounded single-producer/single-consumer (`SPSC`) ring buffers.
   - Handle ring-buffer overflow explicitly: for telemetry/sensor streams, overwrite the oldest frame (keeping the newest reading fresh); for critical fault events, latch the fault flag in a dedicated atomic bitmask.
2. **ROS 2 QoS & Executor Hygiene:**
   - Match Quality-of-Service profiles to physical signal semantics:
     - **High-rate sensors (`/scan`, `/imu`, `/odom`):** `BEST_EFFORT`, `VOLATILE`, `KEEP_LAST(1–5)` so stale frames never pile up behind slow subscribers.
     - **Safety stops, maps & config (`/cmd_estop`, `/map`, `/robot_description`):** `RELIABLE`, `TRANSIENT_LOCAL` (latched) so late-joining nodes receive the latest state immediately.
   - Isolate blocking callbacks (heavy LiDAR/vision inference, service calls) into separate `MutuallyExclusiveCallbackGroup`s inside a `MultiThreadedExecutor` so they never starve timer callbacks.

### B. Safety Interlocks, Watchdogs & Actuator Limits

3. **Hardware & Software Command Watchdogs:**
   - Enforce two independent watchdog layers:
     - **Software Layer:** On every control tick, check `now_mono - last_cmd_mono > cmd_timeout_ms` (`100–250ms` for mobile robots); on expiry, zero target velocity and log a single rate-limited transition warning.
     - **MCU Hardware Layer:** Enable the microcontroller's independent hardware watchdog timer (`IWDT`) fed strictly at the end of a healthy main loop cycle so firmware hangs trigger an immediate safe reset.
4. **Input Validation & Physical Clamping:**
   - Reject `NaN`, `Inf`, and out-of-range commands before writing to DAC/PWM/motor registers.
   - Apply **amplitude clamping** (`min/max` torque, speed, angle) and **slew-rate limiting** (`max_accel * dt`) so sudden step commands or noisy joystick spikes cannot strip gears, brown out batteries, or flip the chassis.
5. **Anti-Windup & Bumpless Reset in PID Loops:**
   - Clamp the integral accumulator (`i_term`) whenever output saturates, guard derivative calculations against `dt <= 0` or sensor dropout spikes (filter the derivative term), and zero the integrator whenever transitioning from `DISABLED`/`ESTOP` back to `ACTIVE`.

### C. Wire Protocols, Framing & Hardware Bridge Hygiene

6. **Robust Binary Serial / UDP Framing:**
   - Structure packets deterministically:
     `[SYNC_0: 0xAA] [SYNC_1: 0x55] [MSG_TYPE: u8] [SEQ: u8] [LEN: u16 LE] [PAYLOAD: N bytes] [CRC16: u16 LE]`
   - Track CRC mismatches, dropped sequence gaps, and sync resets via monotonic counters surfaced to diagnostics—never silently discard corrupted frames without telemetry.
7. **Deterministic Device Enumeration & Hot-Plug Recovery:**
   - Never hardcode fragile OS device paths like `/dev/ttyUSB0` or `COM3` that shift across reboots or USB hubs. Bind devices by persistent identifiers (`/dev/serial/by-id/...`, udev rules, or USB `VID:PID` + serial number).
   - Handle physical unplug/re-plug exceptions inside a non-blocking reconnect state machine with capped exponential backoff (`200ms -> 5s`), keeping upstream telemetry nodes alive in a `DISCONNECTED` degraded state.

### D. Coordinate Frames, SI Units & Diagnostics

8. **Explicit SI Units & REP-103 Conventions:**
   - Standardize all internal math and wire messages on strict SI units (`meters`, `radians`, `m/s`, `rad/s`, `seconds`) with standard right-handed axes (`+X` forward, `+Y` left, `+Z` up).
   - Include unit suffixes in variable names when crossing hardware boundaries (`wheel_rpm`, `ticks_per_rev`, `pulse_width_us`, `voltage_mv`) to eliminate unit-conversion crashes.
9. **Throttled Telemetry & Structured Health Heartbeats:**
   - Rate-limit diagnostic logs inside fast loops (e.g., max `1 Hz` per fault key) so a loose sensor cable does not fill flash storage or saturate UART bandwidth with repeated warnings.
   - Publish a compact periodic health frame containing `uptime_ms`, `loop_jitter_us`, `battery_mv`, `fault_bitmask`, and `link_state` so dashboards render instant hardware status.

---

## Edge Robotics & Hardware Safety Matrix

| # | Hardware / Control Failure Mode | Root Cause | Mandatory Engineering Control |
| :--- | :--- | :--- | :--- |
| **1** | Runaway Motors on Link Loss | Actuators hold last velocity when commands stop | `100–250ms` command watchdog forcing zero-velocity / safe state |
| **2** | Jitter / Missed Control Deadlines | Disk I/O, sockets, or `malloc` inside control tick | Separate RT loop + pre-allocated SPSC ring buffer to telemetry thread |
| **3** | PID Explosion / EKF Divergence | Using NTP-adjusted wall clock for `dt` | Strictly monotonic steady clock + `dt > 0` guard + anti-windup |
| **4** | Corrupted Commands Over UART/USB | Fixed-size `read()` without packet integrity check | Byte-stream state machine + `0xAA55` sync + length + CRC-16 check |
| **5** | Broken Port After Reboot | Hardcoded `/dev/ttyUSB0` or `COM3` paths | Persistent `/dev/serial/by-id/...` or USB `VID:PID` + serial lookup |
| **6** | Stale LiDAR / IMU Latency Spike | Using `RELIABLE` + deep queue on high-rate sensors | ROS 2 `BEST_EFFORT`, `VOLATILE`, `KEEP_LAST(1–5)` QoS profile |
| **7** | Mechanical Shock / Brownout | Unclamped step commands or `NaN`/`Inf` outputs | `isfinite()` guard + amplitude clamp + slew-rate acceleration limit |
| **8** | Firmware Hang Leaving Relays On | Infinite loop or bus lockup on microcontroller | Independent hardware watchdog timer (`IWDT`) fed per healthy cycle |
| **9** | Flash Full / Console Saturation | Unthrottled `ERROR` logs inside a `100Hz` loop | Per-key rate-limited logging (`<= 1 Hz`) + atomic fault bitmask |
| **10** | Inverted Steering / Frame Crash | Mixed degrees/radians or mismatched axis frames | SI units internally + REP-103 (`+X` fwd, `+Y` left, `+Z` up) + unit suffixes |

---

## Delivery Gate Checklist (run before reporting)

- [ ] **Real-Time Loop Isolation:** Control/PID ticks perform zero blocking I/O, network calls, or dynamic heap allocations, communicating with UI/logging/AI threads exclusively via bounded ring buffers
- [ ] **Watchdog & Fail-Safe Actuation:** Every actuator enforces an explicit safe state, a `100–250ms` command-loss watchdog, `isfinite()` validation, amplitude clamping, and slew-rate limiting (plus hardware `IWDT` on MCUs)
- [ ] **Framing, Timing & Enumeration:** Binary serial/UDP links use sync headers, explicit endianness, and CRC validation; all `dt` and timeout math uses monotonic steady clocks; devices bind via persistent IDs rather than raw port indices
- [ ] **ROS 2 QoS & Frame Hygiene:** High-rate sensor streams use `BEST_EFFORT`/`KEEP_LAST` QoS, safety/map topics use `RELIABLE`/`TRANSIENT_LOCAL`, and all internal kinematics enforce SI units and explicit coordinate frames
- [ ] **Telemetry & Degraded Recovery:** Unplug/disconnect events transition cleanly to a safe `DISCONNECTED` state with backoff reconnect, and error logs inside fast loops are rate-limited (`<= 1 Hz`)