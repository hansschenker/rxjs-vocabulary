# 06 — Semantic Composition

[Grammar index](README.md) · [Next: Semantic Operator Naming](07-semantic-operator-naming.md)

**The composition of reactive behavior itself.**

The four First Principles vocabularies describe structure, responsibility, behavior and specialization. RSG refines how we express behavior in terms of smaller semantic elements.

```text
Reactive Operator
    = Family
    + Value Selection
    + Behavioral Qualification
    + Strategy
    + Parameterization
```

Here + means semantic composition, not arithmetic, string concatenation or an assertion that all five fields are mandatory. The same word can have different roles in different families. The grammar must reject incompatible combinations rather than blindly generate names.

```mermaid
flowchart LR
    I["User intention"] --> F["Family / responsibility"]
    F --> P["Selection, qualification, strategy"]
    P --> S["Specialize: parameters and sources"]
    S --> V["Validate topology, lifecycle and constraints"]
    V --> O["Select implementation"]
    O --> T["Verify behavior"]
```

## Example: live search

Intention: When the user stops typing for 300 ms, request results for the latest query. Replace obsolete request connections.

| Dimension | First behavior | Second behavior |
| --- | --- | --- |
| Semantic family/stem | Gate | Dynamic inner execution |
| Selection | Latest | Not a value-selection policy |
| Strategy | AfterSilence | Replace |
| Parameterization | Time(300ms) | Inner selector search |
| Canonical identifier | TIM.Quiet | CON.Latest |
| RxJS realization | debounceTime(300) | switchMap(search) |

```ts
const results$ = query$.pipe(
  debounceTime(300),
  switchMap(search)
);
```

This is a description until subscribed. A newer accepted query closes the previous request connection; underlying work stops only if its producer supports teardown. Neither operator shares execution. Error, sharing, scheduling and view lifetime policies must be chosen separately as required.

## Complementary directions

Analysis: RxJS operator → decompose into policies → document and verify.

Construction: user intention → identify policies → compose → validate → select RxJS realization → verify.

The grammar operates at the semantic level. The Reactive Semantic Matrix classifies behaviors, RKUs carry detailed machine-readable knowledge, and the Construction Engine uses these resources to reason about implementation. This is a proposal for their integration, not an assertion that the compiler or data integration already exists.
