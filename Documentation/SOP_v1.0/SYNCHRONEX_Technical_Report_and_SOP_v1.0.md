# Intelligent Industrial Power Distribution & Automated Load Management
**Technical Report & SOP — v1.0**
Prince Kumar, Sandip University, Nashik. 27 December 2026.
Source revision: `444d9a10746d3f23e5af37f627b69bcca225cde3`
> **Safety:** software-only isolated simulation; no physical PLC or certified protection.

## 1. Cover and metadata
[SYNCHRONEX](https://github.com/iamprince3/SYNCHRONEX) | [LinkedIn](https://www.linkedin.com/in/prince-kumar782/)

## 2. Executive summary
Allocate 24 virtual electrical loads across limited source and transformer capacity without exceeding modeled budgets. Make priority, demand deficits, energy and alarm states visible.
Native Ladder prioritizes critical, essential and discretionary loads, checks bank kVA and source kW budget, and calculates delivered power from modeled feedback. Three virtual sources are mutually exclusive.
| Metric | Recorded evidence |
|---|---|
| Core logic | 15 LD programs; 963 application networks + 1 initialization rung |
| Build | 0 errors / 0 warnings |
| Native acceptance | 63/63 observed assertions; final integrated smoke 15/15 |
| Preferred source | 92 kW, 115 kVA, 69 kvar; 16 loads served |
| Trace | 10 channels, 79 samples per channel |

## 3. PC prerequisites
CODESYS V3.5 SP22 Patch 5; Control Win V3 x64 3.5.22.50; MainTask 100 ms; compatible native Visualization, Trace and Alarm Manager
SYNCHRONEX.project or project-only SYNCHRONEX.projectarchive; extracted archive independently rebuilt cleanly. Do not reuse production gateway settings.
No physical GSD/EDS or IP mapping; isolated virtual target.

## 4. System architecture and modeled BOM
```text
CODESYS Development System ↔ isolated local simulation target
Native program ↔ native HMI / modeled I/O
Physical partner addresses and plant IPs: not applicable.
```
| Component | Specification | Qty |
|---|---|---|
| Virtual sources | 100 / 70 / 40 kW | 3 |
| Virtual transformer budgets | 63 kVA each | 2 |
| Fictional loads | Balanced 400 V, common PF 0.8 | 24 |
| Native HMI | 10 screens; 403 elements | 1 suite |

## 5. I/O and tags
Actual selected symbolic variables; no physical addresses.
| Address | Tag | Type | Initial value |
|---|---|---|---|
| Symbolic | GVL_SYNCHRONEX.xStart | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.xStop | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.xReset | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.xAuto | BOOL | TRUE |
| Symbolic | GVL_SYNCHRONEX.xManual | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.xMaintenance | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.xDisableS1 | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.xDisableT1 | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.rCycleSec | REAL | 0.1 |
| Symbolic | GVL_SYNCHRONEX.rVoltageNominal | REAL | 400 |
| Symbolic | GVL_SYNCHRONEX.rSource1Rated | REAL | 100 |
| Symbolic | GVL_SYNCHRONEX.rT1Rated | REAL | 63 |
| Symbolic | GVL_SYNCHRONEX.xReqA01 | BOOL | TRUE |
| Symbolic | GVL_SYNCHRONEX.xFaultA01 | BOOL | FALSE |
| Symbolic | GVL_SYNCHRONEX.rRatedA01 | REAL | 2 |
| Symbolic | GVL_SYNCHRONEX.xAlarmNoSource | BOOL | Not specified |
| Symbolic | GVL_SYNCHRONEX.xAlarmT1 | BOOL | Not specified |

## 6. Control philosophy
- Automatic: deterministic priority ordering under rating constraints.
- Manual: individual requests remain constrained by source and transformer budgets.
- Maintenance: native selection exists; do not infer equipment isolation or lockout/tagout.
```mermaid
flowchart TD
  S1["Validate simulated configuration"] --> S2
  S2["Select a single available virtual source"] --> S3
  S3["Check request and fault inputs"] --> S4
  S4["Allocate critical, essential, discretionary loads"] --> S5
  S5["Compute feedback, P/Q/S, I and kWh; publish alarms"] --> S6
  S6["STOP inhibits run; restore safe defaults"]
```
Apparent power S = P / PF; reactive power Q = sqrt(S² − P²); balanced current I = 1000S / (sqrt(3) × V). For P = 92 kW, PF = 0.8, V = 400 V: S = 115 kVA, Q = 69 kvar, I ≈ 165.99 A. Energy integrates delivered kW × cycle seconds / 3600.

## 7. PLC program structure
- PLC_PRG / MainTask: central initialization and cyclic calls.
- PRG_M01 through PRG_M15 are native LD; no ST application bodies.
- R_TRIG, TON, counters, comparisons, arithmetic and contacts/coils. Acceptance harness is separate.

## 8. Key logic
Actual excerpt:
```text
N1 | Source 1 validity | contacts/coils
N2 | Source 1 restoration delay | TON;
N3 | Source 2 validity | contacts/coils
N4 | Source 2 restoration delay | TON;
N5 | Source 3 validity | contacts/coils
N6 | Source 3 restoration delay | TON;
N7 | Source 1 preferred | contacts/coils
```
[Original source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Documentation/Native_Ladder_Network_Documentation.csv)

## 9. Safety and alarms
| Code | Trigger | Response | Recovery |
|---|---|---|---|
| NoSource | GVL_SYNCHRONEX.xAlarmNoSource | xNoSupplyFault | Clear simulated cause first; ack does not remove cause. |
| T1 | GVL_SYNCHRONEX.xAlarmT1 | xOverT1 | Clear simulated cause first; ack does not remove cause. |
| T2 | GVL_SYNCHRONEX.xAlarmT2 | xOverT2 | Clear simulated cause first; ack does not remove cause. |
| Deficit | GVL_SYNCHRONEX.xAlarmDeficit | xRunLatch&xDemandDeficit | Clear simulated cause first; ack does not remove cause. |
| Measurement | GVL_SYNCHRONEX.xAlarmMeasurement | xMeasurementFault | Clear simulated cause first; ack does not remove cause. |
| Motor | GVL_SYNCHRONEX.xAlarmMotor | xRunLatch&xMotorMismatch | Clear simulated cause first; ack does not remove cause. |
| PF | GVL_SYNCHRONEX.xAlarmPF | xLowPF | Clear simulated cause first; ack does not remove cause. |
| Distribution | GVL_SYNCHRONEX.xAlarmDistribution | xDistDegraded | Clear simulated cause first; ack does not remove cause. |
| Fault | GVL_SYNCHRONEX.xAlarmFault | xFaultLatched | Clear simulated cause first; ack does not remove cause. |

## 10. New PC execution SOP
1. Open the native file or extract the project-only archive into a fresh folder.
2. Verify MainTask 100 ms and GVL_SYNCHRONEX.rCycleSec = 0.1; build.
3. Verify GVL_SYNCHRONEX_TEST.xTestEnable = FALSE; choose Online > Simulation, login and start only virtual target.
4. Use VISU_Main; pulse xStart TRUE then FALSE; xStop dominates. Watch source and bank residual capacity.
5. For acceptance only arm the native harness, check completion and counters, then disable it and stop/log out.

## 11. Troubleshooting
| Issue | Handling |
|---|---|
| First native acceptance 34 pass / 29 fail | Missing timer Q output publication corrected in LD; unchanged cases then passed 63/63. |
| Native UI import issue | Quoted input literals and alarm enum generation corrected; retain logs. |
| WebVisu / AlarmStorage | Configuration exists; browser serving and persistent alarm history require separate validation. |

## 12. HMI evidence and conclusion
Synthetic common PF and balanced voltage; no fault-level, harmonics, physical device or protection validation. Individual screenshots of all 963 networks unavailable; exact native searchable listings retained in ladder-only PDF.

### Functional test evidence
All 63 corrected native recorded assertions; original first failed run is retained in the repository.
| Test | Expected | Observed | Status |
|---|---|---|---|
| T01 Valid model configuration | true | TRUE | PASS |
| T02 24-load full requested demand | 186 ± 0.001 | REAL#186 | PASS |
| T03 Default preferred source selection | 1 ± 0.001 | REAL#1 | PASS |
| T04 No delivery while stopped | 0 ± 0.001 | REAL#0 | PASS |
| T05 Run permit disabled | false | FALSE | PASS |
| T06 No served virtual loads | 0 ± 0.001 | REAL#0 | PASS |
| T07 Auto run permission | true | TRUE | PASS |
| T08 Greedy allocation under 100 kW source and bank caps | 92 ± 0.001 | REAL#92 | PASS |
| T09 Reactive power Q=.75P | 69 ± 0.001 | REAL#69 | PASS |
| T10 Apparent power S=1.25P | 115 ± 0.001 | REAL#115 | PASS |
| T11 Overall power factor | 0.8 ± 0.001 | REAL#0.8 | PASS |
| T12 Bank A line current at 55 kVA | 79.38566201500001 ± 0.015 | REAL#79.3856659 | PASS |
| T13 Aggregate line current | 165.988202395 ± 0.02 | REAL#165.9882 | PASS |
| T14 Individually served load count | 16 ± 0.001 | REAL#16 | PASS |
| T15 All six critical loads served | 100 ± 0.02 | REAL#100 | PASS |
| T16 Residual selected-source active-power budget | 8 ± 0.001 | REAL#8 | PASS |
| T17 Positive native energy integration | > 0.0001 | REAL#0.0391944535 | PASS |
| T18 Secondary virtual supply selection | 2 ± 0.001 | REAL#2 | PASS |
| T19 70 kW source greedy delivered power | 65 ± 0.001 | REAL#65 | PASS |
| T20 13 independently served loads | 13 ± 0.001 | REAL#13 | PASS |
| T21 Primary not selected | false | FALSE | PASS |
| T22 Secondary selected | true | TRUE | PASS |
| T23 Tertiary virtual supply selection | 3 ± 0.001 | REAL#3 | PASS |
| T24 40 kW source greedy delivered power | 36 ± 0.001 | REAL#36 | PASS |
| T25 9 served loads | 9 ± 0.001 | REAL#9 | PASS |
| T26 Critical load continuity | 100 ± 0.02 | REAL#100 | PASS |
| T27 Residual tertiary budget | 4 ± 0.001 | REAL#4 | PASS |
| T28 No selected virtual source | true | TRUE | PASS |
| T29 No phantom real power | 0 ± 0.001 | REAL#0 | PASS |
| T30 All virtual feedback off | 0 ± 0.001 | REAL#0 | PASS |
| T31 No-source alarm active | true | TRUE | PASS |
| T32 Critical production service unavailable | 0 ± 0.001 | REAL#0 | PASS |
| T33 Recovered tertiary delivered load | 36 ± 0.001 | REAL#36 | PASS |
| T34 Run request retained during temporary modeled source loss | true | TRUE | PASS |
| T35 A-bank delivery zero | 0 ± 0.001 | REAL#0 | PASS |
| T36 B-bank apparent limit independently respected | 48 ± 0.001 | REAL#48 | PASS |
| T37 One-bank degradation | true | TRUE | PASS |
| T38 B-bank delivery zero | 0 ± 0.001 | REAL#0 | PASS |
| T39 A-bank apparent limit independently respected | 44 ± 0.001 | REAL#44 | PASS |
| T40 Faulted virtual cooling fan has no feedback | false | FALSE | PASS |
| T41 Motor discrepancy advisory active | true | TRUE | PASS |
| T42 Faulted load removed from allocation | 86.5 ± 0.001 | REAL#86.5 | PASS |
| T43 Stop immediately prevents actual delivery | 0 ± 0.001 | REAL#0 | PASS |
| T44 STOP dominates simultaneous START | false | FALSE | PASS |
| T45 Exclusive manual mode | true | TRUE | PASS |
| T46 Transition requires new start | false | FALSE | PASS |
| T47 Only A01 and B01 requested/delivered | 4.5 ± 0.001 | REAL#4.5 | PASS |
| T48 Exactly two actual modeled loads | 2 ± 0.001 | REAL#2 | PASS |
| T49 No unmet requested channels | 0 ± 0.001 | REAL#0 | PASS |
| T50 All requested critical service | 100 ± 0.02 | REAL#100 | PASS |
| T51 Measured kWh increment minus P × actual scan delta × configured cycle duration | 0 ± 0.00002 | REAL#5.844049E-08 | PASS |
| T52 Measurement invalidity latches model fault | true | TRUE | PASS |
| T53 Invalid measurements prevent actual delivery | 0 ± 0.001 | REAL#0 | PASS |
| T54 Invalid measurement alarm active | true | TRUE | PASS |
| T55 Reset after clear and stopped condition | false | FALSE | PASS |
| T56 Reset cannot restart the model | false | FALSE | PASS |
| T57 Exclusive maintenance mode | true | TRUE | PASS |
| T58 Maintenance rejects START | false | FALSE | PASS |
| T59 No virtual electrical load in maintenance | 0 ± 0.001 | REAL#0 | PASS |
| T60 Automatic mode restored | true | TRUE | PASS |
| T61 Stopped reset clears metered energy | 0 ± 0.001 | REAL#0 | PASS |
| T62 All default load requests restored | 186 ± 0.001 | REAL#186 | PASS |
| T63 Preferred virtual source restored | 1 ± 0.001 | REAL#1 | PASS |
[Full source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Verification/Run02_Core_63Pass/Native_Acceptance_Observed_Results.csv)
![Original native LD editor: source selection](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/03_M03_Source_Selection_Rungs_13_16.jpg)
Original native LD editor: source selection — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/03_M03_Source_Selection_Rungs_13_16.jpg)
![Original native LD editor: timer Q publication](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/03_M03_TON_Q_Coils_Rungs_19_23_Record_085842_t009.jpg)
Original native LD editor: timer Q publication — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/03_M03_TON_Q_Coils_Rungs_19_23_Record_085842_t009.jpg)
![Actual running native main HMI](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Native_HMI/01_VISU_Main_Live.jpg)
Actual running native main HMI — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Native_HMI/01_VISU_Main_Live.jpg)
![Actual stopped native main HMI](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Native_HMI/02_VISU_Main_Stopped_Run_Record_094408_t090.jpg)
Actual stopped native main HMI — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Native_HMI/02_VISU_Main_Stopped_Run_Record_094408_t090.jpg)
![Figure from actual native Trace CSV, not screenshot](https://github.com/iamprince3/SYNCHRONEX/raw/main/Documentation/Figures/Actual_Native_Trace_Power_Chart.png)
Figure from actual native Trace CSV, not screenshot — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Documentation/Figures/Actual_Native_Trace_Power_Chart.png)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/03_M03_Source_Conflict_Rungs_11_14_Record_085842_t007.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/03_M03_Source_Conflict_Rungs_11_14_Record_085842_t007.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/03_M03_Validity_and_TON_Rungs_01_06_Record_085842_t001.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/03_M03_Validity_and_TON_Rungs_01_06_Record_085842_t001.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/15_M15_HMI_Diagnostics_Live_Rungs_13_16_Record_094408_t102.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/15_M15_HMI_Diagnostics_Live_Rungs_13_16_Record_094408_t102.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Arm_and_Initialize_Record_094408_t150.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Arm_and_Initialize_Record_094408_t150.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Live.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Live.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Live_Sequence_Advance_Record_094408_t126.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Live_Sequence_Advance_Record_094408_t126.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Live_T12_Current_Threshold_Record_094408_t114.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Ladder_Logic/Native_TestPhase_30_Live_T12_Current_Threshold_Record_094408_t114.jpg)
![Original native CODESYS Ladder or HMI view; representative coverage only](https://github.com/iamprince3/SYNCHRONEX/raw/main/Screenshots/Native_HMI/VISU_Main_Editor.jpg)
Original native CODESYS Ladder or HMI view; representative coverage only — [source](https://github.com/iamprince3/SYNCHRONEX/blob/main/Screenshots/Native_HMI/VISU_Main_Editor.jpg)

### Engineering source documents
- [Documentation/SYNCHRONEX_Technical_Report.pdf](https://github.com/iamprince3/SYNCHRONEX/blob/main/Documentation/SYNCHRONEX_Technical_Report.pdf)
- [Documentation/SYNCHRONEX_Ladder_Logic.pdf](https://github.com/iamprince3/SYNCHRONEX/blob/main/Documentation/SYNCHRONEX_Ladder_Logic.pdf)
- [Documentation/Native_Ladder_Network_Documentation.csv](https://github.com/iamprince3/SYNCHRONEX/blob/main/Documentation/Native_Ladder_Network_Documentation.csv)
- [Documentation/PLC_Variable_List_v2.csv](https://github.com/iamprince3/SYNCHRONEX/blob/main/Documentation/PLC_Variable_List_v2.csv)
- [Verification/Run02_Core_63Pass/Native_Acceptance_Observed_Results.csv](https://github.com/iamprince3/SYNCHRONEX/blob/main/Verification/Run02_Core_63Pass/Native_Acceptance_Observed_Results.csv)
- [Verification/Native_Final_Smoke_Results.json](https://github.com/iamprince3/SYNCHRONEX/blob/main/Verification/Native_Final_Smoke_Results.json)
- [Verification/Native_Archive_Restore.log](https://github.com/iamprince3/SYNCHRONEX/blob/main/Verification/Native_Archive_Restore.log)
