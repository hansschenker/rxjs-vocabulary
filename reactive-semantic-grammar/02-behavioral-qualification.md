# 02 — Behavioral Qualification

[Grammar index](README.md) · [Next: Temporal Strategies](03-temporal-strategies.md)

**Question: Under which conditions, with which dependencies, or for how long does the behavior apply?**

With, When and While qualify selection; they do not identify the selected value themselves.

| Element | Semantic role | Example intention |
| --- | --- | --- |
| With | Coordinate with another source | Combine latest with another source |
| When | Upon a control event | Release latest when a notifier emits |
| While | As long as a condition holds | Take all while predicate holds |
| Until | Up to a terminating condition or signal | Take all until stop emits |
| After | Following a boundary or event | Take all after start emits |
| Before | Prior to a boundary | Forward values before a closing event |
| Every | At each occurrence or interval | Sample every periodic tick |
| Unless | Except when a condition holds | Suppress a value unless eligible |
| If | Subject to a condition | Select an execution conditionally |
| During | Within an active region | Forward values during an open gate |

These are semantic candidates, not interchangeable RxJS suffixes. With, for example, identifies a coordination relationship, not which source triggers output. When can qualify a one-shot or recurrent control; While can mean per-value testing, or continuous control, which are not identical.

## Data Source and Control Source

A data source carries the packages of interest. A control source regulates selection, activation, release, or termination. The data source can also activate its own control lifetime.

```text
Data Source    ----> [ Reactive Behavior ] ----> Downstream
Control Source ----> [ Control Policy    ]
```

Distinguish control activation, ownership and dependency. An activation event does not necessarily own the resulting execution. Closing an owned subscription is not necessarily stopping an independently shared producer.

| Semantic alias | Representative RxJS realization |
| --- | --- |
| gateAllWhile | takeWhile(predicate) |
| gateAllUntil | takeUntil(notifier$) |
| gateAllAfter | skipUntil(notifier$) |
| gateLatestWhen | sample(notifier$) |
| combineLatestWith | combineLatestWith(other$) |

The examples imply specific boundary and trigger policies; e.g., takeWhile terminates on the first failing predicate (default exclusive), while skipUntil opens on the notifier's next notification and remains open. A temporary gate that can reopen is a different behavior.
