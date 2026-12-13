# 08 — RxJS Operator Mapping

[Grammar index](README.md) · [Next: Composition Constraints](09-composition-constraints.md)

The mapping relates user intention, proposed semantic aliases and representative RxJS 7.8.2 implementations.

| Intention | Semantic alias | RxJS realization | Canonical strategy |
| --- | --- | --- | --- |
| Latest fresh value at periodic ticks | gateLatestPeriodic | sampleTime(d) | TIM.Sample |
| Latest fresh value upon a notifier | gateLatestWhen | sample(notifier$) | TIM.Sample |
| Latest at end of data-activated duration | gateLatestTrailing | auditTime(d) / audit(sel) | TIM.Audit |
| First immediately, then suppress during duration | gateFirstLeading | throttleTime(d) / throttle(sel), leading only | TIM.Limit |
| Latest after quiet interval | gateLatestAfterSilence | debounceTime(d) / debounce(sel) | TIM.Quiet |
| Every value while predicate holds, then terminate | gateAllWhile | takeWhile(predicate) | LIF.Take |
| All values until notifier emits | gateAllUntil | takeUntil(notifier$) | LIF.Terminate |
| All values after notifier emits | gateAllAfter | skipUntil(notifier$) | LIF.Skip |
| All values matching predicate | selectAllMatching | filter(predicate) | VAL.Select |
| Value at position | selectNth | elementAt(index) | selection; consult RSM |
| First matching value | selectFirstMatching | first(predicate) | selection; consult RSM |
| Final matching value | selectLastMatching | last(predicate) | selection; consult RSM |
| Latest values with another source | combineLatestWith | combineLatestWith(other$) | COO.Latest |

The four gate aliases are the initial reference example. The remaining aliases are working candidates. Parameter types distinguish fixed from dynamic control; for example, sample(notifier$) is not necessarily periodic. Default or configured behaviors, empty-input cases, error conditions and termination must be included in any precise mapping.

combineLatestWith emits on any participating source after all have supplied an initial value; withLatestFrom instead emits on primary-source notifications after secondary readiness. Both coordinate latest values, but their triggering policies differ. The selection word Latest and qualifier With alone do not distinguish them.

An implementation can be a single operator, an option combination or a pipeline. Do not force a one-to-one mapping. Validate against the version-specific RKU and temporal traces before using the mapping for automatic construction.
