# Native architecture and cyclic task order

```
Native virtual source inputs (S1, S2, S3) ──┐
Virtual transformer availability (A, B)  ├─> 15 deterministic LD programs
24 requested virtual loads / faults      ┘
                     |
          Native MainTask / 100 ms
                     |
   Init -> Mode -> Source -> Transformer -> Distribution
     -> Demand -> Ordered allocation -> Model feedback
     -> Voltage/current -> PF -> Energy -> Faults -> Alarms
     -> Production availability -> HMI diagnostics
                     |
    GVL_SYNCHRONEX shared mathematical model variables
                     |
   Native HMI | native Alarm Manager | native Trace
                     |
       PRG_Acceptance (explicit arm, default disabled)
```

The native task calls independent LD programs sequentially. GVL_SYNCHRONEX contains shared state and model data; all independent modules refer to these typed native tags. The initialization and distribution stages reinitialize budget variables. Demand and allocation use deterministic ranking: critical, essential, discretionary, then fixed alternating bank/ID order. Model feedback follows allocation; motor channels use native 500 ms TON. Power summaries are calculated from actual model feedback, never from commands alone. Module 04 intentionally reports prior-scan apparent loading; all displayed values settle at the next native 100 ms cycle. Module 12 latches a purely supervisory model fault, stopped reset requires the underlying condition cleared.

The acceptance harness is a separate native LD program with scenario timers, explicit input movements to simulated tags, actual comparison assertions, expected/actual observation registers and executed/pass/fail counters. It restores the model to stopped defaults. A false enable is the default. It is not an external simulator.

Native project types, LD function-block instances and operator calls are verified through the CODESYS compiler and actual PLCopen roundtrip export, not inferred from XML alone. See final evidence for actual status.

