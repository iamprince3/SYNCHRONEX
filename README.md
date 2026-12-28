# SYNCHRONEX
## Intelligent Industrial Power Distribution & Automated Load Management System

**Developer:** Prince Kumar, B.Tech Electrical Engineering, Sandip University, Nashik.

SYNCHRONEX is an academic **isolated virtual PLC** power-allocation and monitoring system in native CODESYS Ladder Diagram (IEC 61131-3). It is not physical switchgear control or a certified electrical protection system.

### Verified implementation

| Item | Actual evidence |
|---|---|
| Functional modules | 15 independent native LD programs |
| Application Ladder networks | 963 titled networks, plus one central initialization rung; no ST bodies |
| Native task | MainTask, 100 ms |
| Native compile | 0 errors, 0 warnings; additional code checks 0 errors |
| Functional acceptance | 63/63 actual native assertions and independent readback comparisons PASS; 37.404 s |
| Final integrated smoke | 15/15 PASS; default acceptance harness disabled |
| HMI | 10 native screens, 403 elements, 135 live value bindings, 88 status-color bindings and 41 native write-variable inputs |
| Trace | Native TRACE_SYNCHRONEX recorded 10 channels, 79 samples/channel; actual saved CSV |
| Alarm Manager | Native nine-trigger group and AlarmStorage configuration, live PLC alarm trigger readback verified |
| WebVisu | Native object configuration for VISU_Main/synchronex; browser serving not independently verified |
| Archive | Native project-only projectarchive; independent extraction and clean 0-error, 0-warning rebuild |

### Architecture

![Functional control block diagram](Documentation/Figures/Revised_Functional_Control_Block_Diagram.png)

![Conceptual single-line diagram](Documentation/Figures/Revised_Conceptual_Single_Line.png)

- 24 fictional loads, 2 independent 63 kVA transformer budgets, 3 mutually exclusive mathematical virtual supply choices (100, 70 and 40 kW).
- Priority order: critical, essential, discretionary, with deterministic ordering inside each cohort.
- Requested active demand, source kW residual and bank kVA residual checked before each allocation; measured delivered power based on modeled feedback.
- Native standard timers, edge triggers, counters, contacts, coils, comparisons and arithmetic blocks.
- Balanced 400 V nominal RMS measurements at fixed modeled PF 0.8; P/Q/S, I, energy and service-availability accounting.

### Verified observed scenarios

| Scenario | Actual delivered kW | Additional evidence |
|---|---:|---|
| Preferred source | 92 | 115 kVA, 69 kvar, 0.8 PF, 165.988 A, 16 loads served |
| Secondary source | 65 | 13 served |
| Tertiary source | 36 | 9 served |
| No virtual source | 0 | supervisory alarm triggers |
| Bank A disabled | 48 | independent B-bank budget |
| Bank B disabled | 44 | independent A-bank budget |
| B04 fault injection | 86.5 | affected load excluded |
| Manual A01 + B01 | 4.5 | two requested critical loads served |
| STOP/restoration | 0 | isolated simulator stopped safely |

![Chart from actual native Trace CSV](Documentation/Figures/Actual_Native_Trace_Power_Chart.png)

The trace chart is plotted from genuine native CODESYS Trace data, not a screenshot. Actual runtime logs and the 63-case CSV/JSON records are included. The first native acceptance run observed 34 passes and 29 failures; the missing timer Q output publication was corrected in native LD, then the unchanged test matrix passed 63/63. The final integrated UI build similarly resolved quoted input literals and initial alarm-enum generation issues. Failed and corrected evidence are preserved.

### Open and run

1. Open `SYNCHRONEX.project` using installed CODESYS V3.5 SP22 Patch 5 with CODESYS Control Win V3 x64 3.5.22.50. Alternatively extract `SYNCHRONEX.projectarchive` to a new directory. The archive contains the native project only, not vendor libraries or global PC settings; use the compatible installed CODESYS environment.
2. Verify MainTask interval 100 ms and `GVL_SYNCHRONEX.rCycleSec=0.1` seconds; build. Do not run unless native compile is clean and **built-in Simulation mode** is verified. Do not scan, connect to or operate physical PLCs or electrical equipment.
3. In simulation, start with `GVL_SYNCHRONEX_TEST.xTestEnable=FALSE`. Start/Stop/Reset and simulation fault/mode inputs are native Write Variable actions or CODESYS watch values. To simulate a momentary start, set `GVL_SYNCHRONEX.xStart=TRUE` then return it FALSE; `xStop` dominates. Some controls use a native TRUE/FALSE entry dialog rather than one-click toggle.
4. Use `VISU_Main` and native navigation to monitor model values. Native WebVisu has start view VISU_Main and configured page name `synchronex`; no browser URL is asserted because serving has not been independently verified.
5. For isolated acceptance only, arm `GVL_SYNCHRONEX_TEST.xTestEnable`, then verify native completion and actual test counters. The harness has 20 separate LD POUs and is not included in the 963 application-network count. Restore disabled/stopped defaults after completion and log out.
6. Use the native Trace editor on the isolated simulator to download, start, stop and save. The actual native captured trace is provided. AlarmStorage history persistence and end-user HMI click behavior were not independently verified.

### Actual native screenshots

![VISU_Main — isolated simulation, running](Screenshots/Native_HMI/01_VISU_Main_Live.jpg)

![Source-selection Ladder editor](Screenshots/Ladder_Logic/03_M03_Source_Selection_Rungs_13_16.jpg)

The image gallery contains **12 genuine native CODESYS views**, not generated UI images. See the [Ladder capture index](Screenshots/Ladder_Logic/CAPTURE_STATUS.md) and [HMI capture index](Screenshots/Native_HMI/CAPTURE_STATUS.md). Individual screenshots of all 963 networks are unavailable. The **[162-page complete Ladder Logic PDF](Documentation/SYNCHRONEX_Ladder_Logic.pdf)** contains all nine representative genuine Ladder editor captures (five application and four acceptance harness), followed by all **963 titled application networks + 1 central initialization rung** as searchable native PLCopen node/connection listings. These listings preserve native element IDs and port references; they are exact exported logic, not invented diagrams or individual graphical screenshots. The 979-page native graphical print could not be saved. The [963-network application register](Documentation/Native_Ladder_Network_Documentation.csv), [complete native core PLCopen LD source](Source_Code/Ladder/SYNCHRONEX_Core_Native.plcopen.xml), [native acceptance-harness source](Source_Code/Ladder/SYNCHRONEX_Acceptance_Native.plcopen.xml) and [actual native network-count register](Verification/Native_Core_Network_Count_Actual.csv) are independently available.

### Download and restore

- [Original native project](SYNCHRONEX.project) and [native project archive](SYNCHRONEX.projectarchive).
- [162-page complete Ladder Logic evidence (PDF)](Documentation/SYNCHRONEX_Ladder_Logic.pdf) — representative genuine native editor images and the complete searchable application LD connection listing.
- [64-page technical report (PDF)](Documentation/SYNCHRONEX_Technical_Report.pdf) and [editable Word report](Documentation/SYNCHRONEX_Technical_Report.docx).
- [Actual corrected acceptance results](Verification/Run02_Core_63Pass/Native_Acceptance_Observed_Results.csv), [final integrated smoke results](Verification/Native_Final_Smoke_Results.json), [actual Trace CSV](Verification/Native_TRACE_SYNCHRONEX_Final.csv), and [independent archive restore build](Verification/Native_Archive_Restore.log).
- [SHA-256 and size manifest](MANIFEST_SHA256.csv) covers each tracked file except the manifest itself. Use the GitHub Code > Download ZIP button or clone the repository. For independent integrity checking on Windows from the extracted directory, run the following in PowerShell:

```powershell
$manifest = Import-Csv '.\MANIFEST_SHA256.csv'
foreach ($row in $manifest) {
    $f = Get-Item -LiteralPath $row.Path -ErrorAction Stop
    $hash = (Get-FileHash -LiteralPath $f.FullName -Algorithm SHA256).Hash
    if ($f.Length -ne [long]$row.Bytes -or $hash -ne $row.SHA256) {
        throw "Integrity check failed: $($row.Path)"
    }
}
"Verified $($manifest.Count) files."
```

### Repository structure

- `SYNCHRONEX.project` and `SYNCHRONEX.projectarchive`: original native deliverables.
- `Source_Code/`: actual CODESYS PLCopen LD exports and native GVL declarations; native HMI, Alarm, WebVisu, Trace exports.
- `Documentation/`: complete Ladder Logic evidence PDF, technical report, native network documentation, variable/load/alarm and HMI registers, calculations, architecture, actual native Trace figure.
- `Verification/`: actual compiler and runtime evidence, first failed run, corrected 63-pass run, final 15-pass smoke, native trace and archive restore proof.
- `Screenshots/Ladder_Logic/`: nine genuine native CODESYS captures (five application views, four acceptance harness views); individual screenshot coverage of all 963 rungs is not available.
- `Screenshots/Native_HMI/`: three genuine native VISU_Main captures, including running and stopped states.

All core logic is IEC Ladder. The approved native CODESYS built-in scripting interface was used only to orchestrate IDE import/build, simulation data collection and verification. It is not an application dependency. No external backend, JavaScript, React, Python model, database or external simulation engine is included.

### Limitations

Synthetic balanced nominal voltage and fixed common PF; no measured harmonics, transient network behavior, insulation design, short-circuit calculations, actual transformers/relays/switchgear, physical grid control, certified electrical protection, SCADA communications or field commissioning. Native alarm trigger readback was verified but AlarmStorage history persistence was not independently checked. WebVisu is configured and compiled; native browser-runtime serving is not claimed. See the technical report and exact evidence for the complete scope.
### Licensing

Original project software: [MIT license](LICENSE). [Third-party notices and exclusions](THIRD_PARTY_NOTICES.md).

## Technical report and new-PC SOP (v1.0)

[Technical report & SOP (PDF)](Documentation/SOP_v1.0/SYNCHRONEX_Technical_Report_and_SOP_v1.0.pdf) · [GitHub-readable SOP and Mermaid flowchart](Documentation/SOP_v1.0/SYNCHRONEX_Technical_Report_and_SOP_v1.0.md) · [Supplement SHA-256 checksums](Documentation/SOP_v1.0/SHA256SUMS.txt).

The revised documentation uses recorded repository evidence, distinguishes historical and native/browser simulation results, and does not claim a fresh runtime or physical deployment. Existing engineering reports and restore artifacts remain unchanged.


## Professional engineering portfolio

- [Professional report (PDF)](Documentation/Professional_Portfolio/Professional_Report.pdf) — engineering problem, architecture, implementation, calculations, documented simulation and evidence.
- [Professional presentation (PowerPoint)](Documentation/Professional_Portfolio/Professional_Presentation.pptx) — editable slides with native fade transitions.
- [Professional portfolio SHA-256 checksums](Documentation/Professional_Portfolio/SHA256SUMS.txt).

The files reproduce recorded project evidence; conceptual figures and unverified cases remain explicitly distinguished. Original project source, historical technical reports and SOP remain unchanged.


## Reproduction reference index

Native project/archive; reproduce on CODESYS isolated simulation only.

- Tracked visual or source artifact: [Screenshots/Archived_Review_20261227/VISU_Main_Live_Source1_078.jpg](https://github.com/iamprince3/SYNCHRONEX/blob/5a8e5072335a2e42c0e217ecb5a9efd6fb089962/Screenshots/Archived_Review_20261227/VISU_Main_Live_Source1_078.jpg)
- Tracked visual or source artifact: [Screenshots/Ladder_Logic/15_M15_HMI_Diagnostics_Live_Rungs_13_16_Record_094408_t102.jpg](https://github.com/iamprince3/SYNCHRONEX/blob/5a8e5072335a2e42c0e217ecb5a9efd6fb089962/Screenshots/Ladder_Logic/15_M15_HMI_Diagnostics_Live_Rungs_13_16_Record_094408_t102.jpg)
- Recorded verification material: [Screenshots/Ladder_Logic/Native_TestPhase_30_Arm_and_Initialize_Record_094408_t150.jpg](https://github.com/iamprince3/SYNCHRONEX/blob/5a8e5072335a2e42c0e217ecb5a9efd6fb089962/Screenshots/Ladder_Logic/Native_TestPhase_30_Arm_and_Initialize_Record_094408_t150.jpg)
