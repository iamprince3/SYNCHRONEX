# Native isolated-simulation acceptance runbook

1. Confirm the project is SYNCHRONEX only. Stop any other CODESYS simulation and log out. Do not change their runtime configuration.
2. Confirm the compiled native target and clean compiler output. Enable built-in **Simulation**, explicitly verify simulation mode, then login and start. Do not issue a login while simulation mode is false.
3. Verify xTestEnable = FALSE by default and the explicit native task includes PRG_Acceptance after all model modules.
4. Set GVL_SYNCHRONEX_TEST.xTestEnable = TRUE once, while in the verified isolated simulator. The built-in native LD harness runs 19 phases, captures 63 distinct observations, and sets xTestDone.
5. The run is complete only if xTestDone = TRUE, rExecuted = 63, rPassed+rFailed = 63; record every observation, executed marker and verdict individually. Compare observed data with Native_Acceptance_Matrix.csv.
6. Confirm restored stopped default state, zero model delivery and no forced values. If interrupted, set xTestEnable FALSE, confirm stopped model and log out. Do not misrepresent interrupted runs as full passes.
7. Record native Trace only when the actual trace editor downloads, starts, stops and saves data in the isolated simulator. Native online tag-sampling data is separate evidence, not a substituted native trace claim.
8. All HMI/Alarm Manager/WebVisu objects and screenshots are accepted only if actual native import/build and actual rendering or execution are verified. IDE simulation support for browser webserver and history storage is a separate gate.

The test matrix is a design/expected-result list only until actual native execution.

