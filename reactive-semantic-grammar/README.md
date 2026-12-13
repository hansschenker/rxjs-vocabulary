# Reactive Semantic Grammar (RSG)

### A compositional vocabulary for expressing reactive behavior

**Initial working draft · RxJS 7.8.2 · 13 December 2026**

Created by Hans Schenker with OpenAI ChatGPT (GPT-6.2), building on the [First Principles Vocabulary](../README.md).

> The operator names are vocabulary. The elementary policies are the grammar that gives the vocabulary meaning.

## Motivation

Comparing Sample, Audit, Throttle and Debounce reveals that four different names conceal a common behavioral mechanism: Temporal Gating. They preserve selected data values, suppress others, and differ principally in activation, control restart, selection and emission timing.

Rather than memorize names, identify elementary semantic elements, combine them under explicit constraints, and select a concrete RxJS implementation. We call the resulting combinations **Reactive Compounds**.

| RxJS fixed-duration operator | Semantic alias |
| --- | --- |
| sampleTime | gateLatestPeriodic |
| auditTime | gateLatestTrailing |
| throttleTime (default leading-only) | gateFirstLeading |
| debounceTime | gateLatestAfterSilence |

These aliases describe canonical behavior, not new RxJS APIs or exhaustive contracts. They are grounded in the conversation comparing the four temporal gates.

## Position in our First Principles model

The existing model remains Topology → Family → Strategy → Parameterization → Implementation. RSG refines the expression of behavior within that model; it does not change its canonical family names, 55 strategy identifiers or counts. Gate is a semantic naming stem, not a newly added policy family.

```mermaid
flowchart TD
    V["First Principles Vocabulary · semantic elements"] --> G["RSG · composition and constraints"]
    G --> M["RSM · classified behavior"]
    M --> K["RKU · machine-readable behavior and evidence"]
    K --> C["CSE · construction from intention"]
    C --> R["RxJS 7.8.2 implementation"]
    R -. "analysis and verification" .-> V
```

## Candidate semantic elements

The initial catalogue contains 33 terms across five dimensions. They are a working vocabulary, not a claim of a minimal or mutually exclusive algebra.

| Dimension | Terms | Count |
| --- | --- | ---: |
| Value Selection | All, First, Last, Latest, Next, Nth, Matching, Distinct, Changed, Minimum, Maximum | 11 |
| Behavioral Qualification | With, When, While, Until, After, Before, Every, Unless, If, During | 10 |
| Temporal Strategy | Leading, Trailing, Periodic, AfterSilence | 4 |
| Concurrency Strategy | Overlap, Replace, Queue, Ignore | 4 |
| Control Parameterization | Time, Count, Signal, Predicate | 4 |

## Reading order

1. [Value Selection](01-value-selection.md)
2. [Behavioral Qualification](02-behavioral-qualification.md)
3. [Temporal Strategies](03-temporal-strategies.md)
4. [Concurrency Strategies](04-concurrency-strategies.md)
5. [Control Parameterization](05-control-parameterization.md)
6. [Semantic Composition](06-semantic-composition.md)
7. [Semantic Operator Naming](07-semantic-operator-naming.md)
8. [RxJS Operator Mapping](08-rxjs-operator-mapping.md)
9. [Composition Constraints](09-composition-constraints.md)

## Role in the Construction Engine

Analysis (OP-xx): existing operator → decompose → elementary policies → verified knowledge.

Construction (CSE): intention → identify policies → compose → validate → choose an implementation → verify.

The grammar is a conceptual intermediate representation; it is not yet an executable grammar, compiler, or an exhaustive mapping. Consolidate it after the OP-xx analysis series; do not modify the established operator contracts simply to make names fit.

Related repositories: [rxjs-rsm](https://github.com/hansschenker/rxjs-rsm), [rxjs-rag](https://github.com/hansschenker/rxjs-rag), [rxjs-rku](https://github.com/hansschenker/rxjs-rku), [rxjs-cse](https://github.com/hansschenker/rxjs-cse), [rxjs-cse-plan](https://github.com/hansschenker/rxjs-cse-plan), [rxjs-knowledge-web](https://github.com/hansschenker/rxjs-knowledge-web).

**Analysis discovers the semantic elements. Construction combines the semantic elements.**
