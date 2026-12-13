# 07 — Semantic Operator Naming

[Grammar index](README.md) · [Next: RxJS Operator Mapping](08-rxjs-operator-mapping.md)

**Goal: make the reactive behavior readable from the semantic name.**

A name is a compact projection of an independently specified behavior, not its complete specification.

```text
Gate + Latest + AfterSilence
    -> gateLatestAfterSilence
```

| Family/stem | Selection | Temporal strategy | Semantic alias |
| --- | --- | --- | --- |
| Gate | Latest | Periodic | gateLatestPeriodic |
| Gate | Latest | Trailing | gateLatestTrailing |
| Gate | First | Leading | gateFirstLeading |
| Gate | Latest | AfterSilence | gateLatestAfterSilence |

Use lower camelCase, compositional words, and the clearest unambiguous semantic stem. Behavioral Qualification can occupy the final slot where it is more informative than a temporal strategy: gateAllUntil, gateLatestWhen.

General form: Family + Selection + Qualification + Strategy + Parameterization. Omit irrelevant parts in a human-readable alias, but retain necessary parameters and policy fields in the structured description. No claim is made that every semantic compound has a unique spelling or an existing RxJS counterpart.

Preserve the established Topology, Family.Strategy and Parameterization notation. The gate aliases belong to a semantic naming view; they do not rename the RxJS API or change the TIM family.

Parameter examples:

```text
gateLatestAfterSilence(300ms)
gateLatestWhen(tick$)
gateAllUntil(stop$)
```

These are illustrative semantic expressions, not executable TypeScript. Their mappings depend on the complete behavioral contract. In particular, a trailing throttle with leading enabled is not simply gateFirstLeading; explicitly represent both phases and their selection semantics.
