# 05 — Control Parameterization

[Grammar index](README.md) · [Next: Semantic Composition](06-semantic-composition.md)

**Question: What supplies the concrete control boundary or specialization?**

| Element | Role | Established parameter notation | Examples |
| --- | --- | --- | --- |
| Time | Fixed duration, period, deadline or span | dt, sched | sampleTime, auditTime, bufferTime |
| Count | Number of occurrences or group size | n | take, bufferCount, windowCount |
| Signal | A control source or notifier | sig$, src$, sel | sample, takeUntil, buffer, window |
| Predicate | A value-dependent test or condition | fn, sel | filter, takeWhile, skipWhile |

These four are candidate control parameterizations, not replacements for the full 15-category Parameterization vocabulary.

Distinguish fixed and dynamic control. Fixed duration or count uses a parameter interpreted by an appropriate timer or counter. Dynamic control uses a source, selector or condition whose future events determine a boundary. A predicate can also close over dynamic state, so the category alone does not specify a pure or static condition.

Examples:

```text
Gate + Latest + Periodic + Time(300ms)   -> sampleTime(300)
Gate + Latest + When + Signal(tick$)     -> sample(tick$)
Gate + All + Until + Signal(stop$)       -> takeUntil(stop$)
Select + All + Matching + Predicate(p)   -> filter(p)
```

A duration or count is a value parameter; a notifier is a separate source or an activated control description. Time originates in sources/clocks and schedulers, not in the operator name. Specify scheduler, control subscription and cancellation when relevant.
