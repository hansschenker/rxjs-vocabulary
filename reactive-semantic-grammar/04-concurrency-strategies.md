# 04 — Concurrency Strategies

[Grammar index](README.md) · [Next: Control Parameterization](05-control-parameterization.md)

**Question: What happens when new work arrives while another execution is active?**

| Element | Admission/connection policy | Established strategy | RxJS realization |
| --- | --- | --- | --- |
| Overlap | Admit concurrent work, subject to capacity | CON.Overlap | mergeMap, mergeAll |
| Replace | Unsubscribe previous inner and connect newest | CON.Latest | switchMap, switchAll |
| Queue | Keep new work pending until the active inner completes | CON.Queue | concatMap, concatAll |
| Ignore | Do not start new work while busy | CON.Ignore | exhaustMap, exhaustAll |

In the grammar, Replace explicitly refers to replacement of an active execution, whereas Latest in the selection dimension refers to retention of a data value. The original CON.Latest strategy identifier remains valid and unchanged.

An upstream value can activate an inner connection. The enclosing subscription owns that connection. Normal outer completion does not necessarily terminate active inner work. Errors and downstream cancellation have distinct consequences. Unsubscription cancels the connection; physical cancellation depends on producer teardown.

Capacity is a parameter. A queued job is not yet an active inner execution. Under a finite concurrency cap, overlap can also queue; use a precise admission policy rather than infer semantics from a name alone.

**Temporal restart and concurrency replacement are related but not identical.** Debounce replaces a control duration; switchMap replaces the selected inner execution. Specify which lifetime is being replaced.
