# 01 — Value Selection

[Grammar index](README.md) · [Next: Behavioral Qualification](02-behavioral-qualification.md)

**Question: Which data values participate in the output?**

Value selection chooses packages from the data source. It is separate from value projection (changing package contents), from control qualification (when selection is allowed), and from lifetime termination.

| Element | Meaning | Representative realization |
| --- | --- | --- |
| All | Select every value within the qualified region | takeWhile, takeUntil, skipUntil |
| First | Select the initial value of a specified region | first, take(1), leading throttle |
| Last | Select the final value of a bounded region | last, takeLast(1) |
| Latest | Select the most recently observed value at a control event | sample, audit, debounce |
| Next | Select the next eligible value relative to a reference event | skipUntil(signal$) then take(1) |
| Nth | Select a value at a specified sequence position | elementAt(index) |
| Matching | Select values satisfying a predicate | filter |
| Distinct | Select first occurrences by a key within the retained/reset history | distinct |
| Changed | Select values whose key differs from the last emitted key | distinctUntilChanged |
| Minimum | Select an extremum under an ordering | min |
| Maximum | Select an extremum under an ordering | max |

Minimum and Maximum are candidate selection terms realized via reduction; terminal boundary, ordering/comparator and empty-source behavior are part of their contracts.

## Last versus Latest

**Last requires a defined sequence boundary. Latest requires a point of observation.**

A potentially infinite source can provide its latest observed value repeatedly without ever establishing a final value.

```text
data       --a--b--c--------d--...
control    ------------|----------
Latest     ------------c----------
Last       (requires a final boundary)
```

All does not imply forwarding unconditionally: gateAllWhile forwards every value in its accepted region. First and Latest likewise require a specified region or observation trigger.

## Sensitivity and lossiness

We retain the RSM sensitivity symbols a (value), T (time/temporal relations), a + T (both). Order and position are not necessarily elapsed clock time; distinguish sequence-order dependency from actual duration/scheduler dependency. The table below is a selection-level reading, not a complete operator classification.

| Element | Selection dependency |
| --- | --- |
| All | None by itself; qualification can introduce a or T |
| First, Last, Latest, Next, Nth | Order, boundary or recency (T in the broad temporal reading) |
| Matching | a, unless the predicate also depends on time/state |
| Distinct, Changed | a and sequence/history dependence (a + T in the broad reading) |
| Minimum, Maximum | a for comparison; terminal release additionally depends on a boundary |

Sensitivity describes the behavior's dependencies, not a value's TypeScript type. Use a different symbol such as V for value type where needed to avoid confusion with the T in Cω notation.

Selection other than All is potentially lossy relative to input occurrences. Equal-valued occurrences remain different occurrences. An All selection may still be lossy because of the control policy.
