# 03 — Temporal Strategies

[Grammar index](README.md) · [Next: Concurrency Strategies](04-concurrency-strategies.md)

**Question: What temporal policy controls release of selected values?**

Sample, Audit, Throttle and Debounce are close relatives within Temporal Gating (TIM family in the established vocabulary).

| Element | Meaning |
| --- | --- |
| Leading | Release at the beginning of an activated region |
| Trailing | Release at the ending control event |
| Periodic | Release in response to recurring independent ticks |
| AfterSilence | Release the latest value after a quiet interval |

## The four gates

| Policy | Sample | Audit | Throttle (default) | Debounce |
| --- | --- | --- | --- | --- |
| Canonical alias | gateLatestPeriodic | gateLatestTrailing | gateFirstLeading | gateLatestAfterSilence |
| Control activation | Independent ticks | First data while idle | First data while idle | Every data value |
| Restart on new data | No | No | No | Yes |
| Selection | Latest fresh value | Latest | First | Latest |
| Emission | Tick | Duration ends by signal | Immediately when idle | Quiet duration ends |
| Control dependency | Independent of data activation | Data-activated | Data-activated | Data-activated |
| Fixed-duration sensitivity | T | T | T | T |
| Lossiness | Potentially lossy | Potentially lossy | Potentially lossy | Potentially lossy |

For Sample, periodic describes sampleTime. The general sample operator uses an independent notifier that need not be periodic. Only a fresh value since the previous release is sampled; no repeated emission just because a tick occurs.

The primary typed topology is V* → V*. When showing independent control ports explicitly, sample has data and control inputs. The other three may activate duration/control subscriptions from incoming data. No data projection occurs.

## Common mechanism

```text
Temporal Gate
    Activation  : Independent | FirstWhileIdle | Every
    Restart     : Preserve | Replace
    Selection   : First | Latest
    Emission    : Leading | Trailing | Signal
```

These are elementary policy alternatives, not four separate implementations of an identical state machine. A sufficient operational model also tracks pending-value availability, active control lifetime and termination.

## One common source

An illustrative ongoing source with a fixed duration d = 5, no source completion in the shown interval, and control expiration before a simultaneous source emission:

| Input event | a@1 | b@3 | c@4 | d@8 | e@9 | f@16 |
| --- | --- | --- | --- | --- | --- | --- |
| sampleTime(5) | c@5 | e@10 | f@20 | | | |
| auditTime(5) | c@6 | e@13 | f@21 | | | |
| throttleTime(5) | a@1 | d@8 | f@16 | | | |
| debounceTime(5) | e@14 | f@21 | | | | |

Each result row lists successive output events, not an alignment to the input columns. This hand-derived trace illustrates the policies; it is not a recorded execution test.

## Fixed versus dynamic control

| Fixed duration | Dynamic control |
| --- | --- |
| sampleTime(d, scheduler) | sample(notifier$) |
| auditTime(d, scheduler) | audit(durationSelector) |
| throttleTime(d, scheduler) | throttle(durationSelector) |
| debounceTime(d, scheduler) | debounce(durationSelector) |

Dynamic control may depend on the incoming data value (a + T), e.g. a value-dependent duration selector. An independent control notifier is not necessarily clock-driven. Time is supplied by the sources, duration producers and schedulers; operators define the policy.

## Lifetime distinctions

| Operator | Source completes while a value is pending |
| --- | --- |
| sample | Complete without flushing the pending value |
| audit | Wait for the active duration; release if it emits, then complete |
| throttle | Default leading-only: complete immediately; trailing mode requires separate analysis |
| debounce | Flush pending value immediately, then complete |

The distinction between a duration Observable emitting next and merely completing is significant for dynamic variants; do not infer that completion always releases a value. For source error, pending values are not flushed by these default gates. Downstream unsubscription closes their owned control connections. State is subscription-local; these operators add no sharing.

## Reference implementations

For complete lifecycle and scheduling semantics, consult the version-pinned RxJS 7.8.2 sources:

- [sample](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/sample.ts) / [sampleTime](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/sampleTime.ts)
- [audit](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/audit.ts) / [auditTime](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/auditTime.ts)
- [throttle](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/throttle.ts) / [throttleTime](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/throttleTime.ts)
- [debounce](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/debounce.ts) / [debounceTime](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/debounceTime.ts)

The table captures canonical behavior, not every configuration or synchronous/reentrant edge case.
