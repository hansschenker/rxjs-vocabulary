# 09 — Composition Constraints

[Grammar index](README.md)

A grammar of reactive behavior needs semantic validity rules, not merely a vocabulary and a naming convention.

| Constraint | Reason |
| --- | --- |
| Identify primary and control topology | A data port is not interchangeable with a notifier port. |
| Identify value identity and region | First, Latest, Last and All require a defined region/observation context. |
| Separate activation from release | Independent ticks and data-activated durations are different mechanisms. |
| Specify restart/admission policy | Preserve versus Replace changes which executions survive new events. |
| Distinguish selection from projection | A gate selects original packages; map produces projected packages. |
| Specify temporal control and scheduler | A control event is not necessarily elapsed wall-clock time. |
| Specify terminal behavior | Source completion may discard, flush or wait for active control; error is different. |
| Define lifetime ownership and cancellation | Closing a downstream connection must tear down owned connections; external work may not be cancellable. |
| Specify sharing explicitly | Stateful selection is not sharing. State is normally subscription-local. |
| Account for cardinality and lossiness | Potentially lossy gating differs from non-lossy delay or buffering. |
| Resolve equal-time ordering and reentrancy | A trace requires an event ordering/scheduling model. |
| Validate implementation | A plausible semantic name alone cannot guarantee that an RxJS realization exists. |

## Sensitivity

Preserve the established sensitivity notation a / T / a + T. The analysis used T broadly for temporal or sequence-order relations. For precise reasoning, separately record order, control-event and elapsed-time dependencies. Do not silently classify count-based behavior as clock-time dependent.

Dynamic duration selectors can introduce value sensitivity even when the operator's primary family is Timing. Parameterize the behavior, then classify the resulting dependence.

## Required information before automatic construction

Use a structured semantic description including family, primary topology, data selection, control source/trigger, state, restart/decision policy, emission condition, time/scheduler, termination, cancellation, sharing and parameters. The four gate aliases are concise labels for such descriptions.

This catalogue is an initial conceptual foundation, not a complete constraint system. Finish the OP-xx series, reconcile candidate terms with the RSM and RKUs, then test compositions using the established operator behavior specifications and temporal traces.

**No operator aliases supersede existing RxJS APIs. No automatic grammar implementation or verification suite is introduced by this documentation.**
