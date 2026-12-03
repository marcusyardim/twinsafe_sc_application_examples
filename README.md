# TwinSAFE SC Speed Monitoring — Category 3, PL d (Section 8.1)

Implementation and deterministic verification test bench of **Section 8.1 (*Analog Value Processing with TwinSAFE SC — Speed Monitoring*)** from the *Beckhoff TwinSAFE Application Guide (v3.6.0)*.

This project demonstrates how two non-safety-rated speed and position channels—a standard drive velocity signal over fieldbus and a Sin/Cos encoder position signal transmitted via **TwinSAFE Single Channel (TwinSAFE SC)**—are evaluated in a `1oo2` architecture inside an `EL6910` Safety Logic Controller to achieve **EN ISO 13849-1 Category 3, PL d** ($\text{PFH}_D = 1.45 \times 10^{-8}\text{ h}^{-1}$) and **IEC 62061 SIL 2**.

---

## 1. System Architecture & Hardware Topology

| Terminal / Component | Type | Role in Safety Loop | Diagnostic & Fieldbus Configuration |
| :--- | :--- | :--- | :--- |
| **EK1100** | EtherCAT Coupler | Fieldbus interface to TwinCAT 3 runtime | Standard EtherCAT (`100BASE-TX`) |
| **EL6910** | TwinSAFE Logic | Executes `TwinSafeGroup1.sal` (`1oo2` comparison, speed limit, E-Stop, EDM) | FSoE Master (`Category 3, PL d` / `SIL 2`) |
| **EL1904** | Safe Digital Input | Dual-channel E-Stop (`EStop_In1/2`) and contactor auxiliary feedback (`Feedback_K1_K2`) | Dual-channel discrepancy monitoring via FSoE |
| **EL2904** | Safe Digital Output | Actuates redundant safety contactors `K1` and `K2` | `Current measurement` (`8000:02`) & `Output test pulses` (`8000:03`) active |
| **EL5021-0090** | Sin/Cos Encoder (`1 Vpp`) | Transmits 32-bit `Encoder_Position` over black channel | **TwinSAFE SC** independent CRC polynomial |
| **Standard PLC (`MAIN`)** | `10 ms` Cyclic Task | Simulates drive/encoder kinematics, TwinSAFE group control (`Run`, `ErrAck`), and fault injection | Linked via `.sds` Standard Alias Devices |

---

## 2. Safety Logic (`TwinSafeGroup1.sal`)

![TwinSAFE FBD Network](docs/twinsafe_fbd_network.png)

1. **Position-to-Speed Differentiation (`FBSpeed1`):** Evaluates `Encoder_Position` over a `100 ms` time window to calculate actual mechanical velocity (`counts / 100 ms`).
2. **Drive Speed Scaling (`FBScaling1`):** Scales the standard PLC `Drive_Speed` signal (`1:1`, rounded) to match the encoder speed unit.
3. **1oo2 Plausibility Comparison (`FBCompare1`):** Compares encoder velocity against drive velocity with an allowed deviation of `100` counts (`±10%` tolerance band) and a `500 ms` tolerance window. `IsValid` routes directly to `FBEstop1.EStopIn3`.
4. **Maximum Speed Monitoring (`FBLimit1`):** Enforces a safe speed window of `[0 .. 40,000]` counts / `100 ms`. Exceeding `40,000` drops `STO_Drive` (`InLimit = FALSE`) and trips `FBEstop1.EStopIn4`.
5. **Emergency Stop & Contactor EDM (`FBEstop1` + `FBEdm1`):** De-energizes `K1_K2` (`100 ms` stop delay) on any E-Stop input, overspeed trip, or `1oo2` deviation, while `FBEdm1` monitors contactor feedback (`500 ms` switch-on / `2000 ms` switch-off).

---

## 3. Standard PLC Test Bench & ISA-101 HMI (`VISU_SpeedMonitoring`)

Because `EL6910` safety logic executes on dedicated safety hardware rather than a software emulator, the standard PLC (`MAIN`, `10 ms` cycle) and `VISU_SpeedMonitoring` provide a deterministic verification bench for the Section 8.1 FMEA scenarios and external restart-lock requirements:

| Normal Operation (`State: 30 — Running`) | Overspeed Fault Latch (`State: 90 — SafeStop`) |
| :---: | :---: |
| ![Normal Operation](docs/hmi_normal_operation.png) | ![Overspeed Fault Trip](docs/hmi_fault_trip.png) |

### Deterministic Lifecycle State Machine (`MAIN.nState`)
* **`0` (`Init`):** Safe standstill on startup or interlock drop; `nSimulatedEncoderSpeed` is held at `0` so the 32-bit position integrator remains frozen.
* **`10` (`AckPulse`):** Generates a `200 ms` rising-edge pulse on `bSafetyErrAck` (`ErrorAcknowledgement.sds`) to clear startup or latched safety faults.
* **`20` (`Ready`):** TwinSAFE group enabled (`bSafetyRun = TRUE`), drive held at zero speed awaiting motion command.
* **`30` (`Running`):** Closed-loop nominal tracking (`Drive_Speed == Encoder_Speed`) with live setpoint control (`0 .. 45,000`).
* **`90` (`SafeStop`):** Implements the **EN ISO 13849-1 external restart lock**—latches upon any overspeed or `1oo2` deviation fault and blocks recovery until the fault condition is cleared and explicitly acknowledged via momentary `Reset Fault (ErrAck)`.

---

## 4. FMEA & Functional Verification Matrix

| Test | Verification Scenario | FMEA / Standard Reference | State Transition | Status |
| :---: | :--- | :--- | :---: | :---: |
| **1** | Cold start & startup `ErrAck` pulse | TwinSAFE group initialization | `0 → 10 → 20` | Pass |
| **2** | Normal motion & slider tracking (`5k–38k`) | Nominal `1oo2` speed plausibility | `20 → 30` | Pass |
| **3** | Operational stop & restart | Standard stop without safety trip | `30 → 20 → 30` | Pass |
| **4** | Setpoint slider exceeds `40,000` limit | `FBLimit1` upper threshold trip | `30 → 90` | Pass |
| **5** | Fault latching & momentary `ErrAck` recovery | External restart lock (`EN ISO 13849-1`) | `90 → 10 → 20` | Pass |
| **6** | Button-injected overspeed (`45,000`) | Drive overspeed fault (`FMEA 8.1.2`) | `30 → 90` | Pass |
| **7** | Button-injected `1oo2` encoder stall | Frozen encoder / coupling break (`FMEA 8.1.2`) | `30 → 90` | Pass |
| **8** | Master `System Enable` removal | Immediate safe interlock drop | `30 → 0` | Pass |

---

## 5. Repository Structure & Prerequisites

* **Software:** Beckhoff TwinCAT 3.1 (Build `4026.27` or later) with TwinSAFE Loader / Safety Editor (`TE9000`).
* **Simulation Mode:** To run `VISU_SpeedMonitoring` locally without physical EtherCAT terminals attached, disable **I/O > Devices > Device 1 (EtherCAT)** prior to **Activate Configuration**, then log in (`Alt+F8`) and start (`F5`).
