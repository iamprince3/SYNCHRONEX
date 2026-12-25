# Engineering calculations and virtual-model assumptions

## Fundamental units
- Source real-power budgets: S1 = 100 kW, S2 = 70 kW, S3 = 40 kW.
- Transformer A and B: each 63 kVA available when enabled.
- Common balanced line-to-line nominal RMS voltage: 400 V.
- Fixed nominal inductive power factor of every synthetic load: 0.8.
- Model timestep: 0.1 s (requires verification of native 100 ms task).
- Load IDs and ratings are fictional demonstration parameters; no physical circuit design.

## Derived relationships
For positive delivered real power P in kW:

`Q = P tan(arccos(0.8)) = 0.75 P` kvar  
`S = sqrt(P² + Q²) = 1.25 P` kVA  
`I = 1000 S/(sqrt(3) × 400) = 1.443375673 S` A  
`PF = P/S` if S > 0; otherwise PF = 0 with validity flag false.  
`ΔE = P × Δt_seconds / 3600` kWh.  
`E[n] = E[n−1] + ΔE`.  
`Availability = 100 × delivered requested kW / requested kW`, with defined zero when denominator is zero plus explicit validity flag.

Example: P = 4 kW; Q = 3 kvar; S = 5 kVA; I = 7.216878 A. At constant 4 kW for 60 s, E = 0.066666667 kWh.

A transformer’s 63 kVA budget is equivalent to 50.4 kW at the common fixed PF. All allocated loads consume both an active source kW budget and their bank's apparent kVA budget. An unavailable bank has zero apparent budget. Each allocation updates the residual budgets before the next load decision. Allocation and model-delivered power are separate: virtual motor feedback may be delayed. A budget is reserved immediately on accepted allocation, but measured delivered kW is based only on modeled feedback.

## Analytical expectation table (not native runtime test results)
| Scenario | Selected supply | Expected delivered P | Expected load count | Explanation |
|---|---:|---:|---:|---|
| All default requests, S1 available | 100 kW | 92 kW | 16 | Six critical + eight essential + A08 and B08; further discretionary loads do not fit |
| S1 unavailable, S2 available | 70 kW | 65 kW | 13 | Six critical + seven essential; no remaining load fits |
| S1 and S2 unavailable | 40 kW | 36 kW | 9 | Six critical + first three essential; 4 kW left |
| All sources unavailable | 0 kW | 0 kW | 0 | Virtual allocation inhibited |
| Bank A unavailable, S1 available | 100 kW | 48 kW | 8 | Only 12-load Bank B's 63 kVA constraint; 48 kW fits |
| Bank B unavailable, S1 available | 100 kW | 44 kW | 8 | Only Bank A's 63 kVA constraint; 44 kW fits |
| B04 cooling fan injection | 100 kW | 86.5 kW | 15 | B04's 5.5 kW removed; same discretionary choices fit |
| Manual only A01 and B01 requested | any ≥40 kW | 4.5 kW | 2 | 2 + 2.5; 100% requested critical demand served |
| Model stopped | selected source may remain | 0 kW | 0 | No actual delivery regardless of demand |

Full default demand = A 90 kW + B 96 kW = 186 kW. Critical A 9 kW + B 10.5 kW = 19.5 kW. All critical loads fit even on the 40 kW tertiary synthetic source when banks are available.

At nominal 92 kW total, Q = 69 kvar; S = 115 kVA; current = 165.9882 A; A P = 44 kW, A S = 55 kVA, A current = 79.38566 A; B P = 48 kW, B S = 60 kVA. Aggregate source utilization = 92%. Actual delivery ratio = 92 /186 × 100 = 49.4623656%; requested critical ratio = 100%. 

## Guard and reporting conventions
- No zero divisor in PF and availability; guarded nominal current multiplier is valid only under fixed common 400 V/PF assumptions.
- Energy reset is permitted only when stopped. Unmet service accounting uses unmet kW only when a run request is active; unmet energy is not consumption.
- The transformer temperature display is a clearly labeled synthetic illustrative indicator: 25 °C + 0.5 °C × loading percent. It is not a thermal simulation, thermal protection model, or real measurement.
- HMI values read actual PLC variables and do not contain a parallel computation engine.
- Source preference and virtual load allocation are educational supervisory behavior; no physical electrical-design recommendation, relay settings, or certified protection.

