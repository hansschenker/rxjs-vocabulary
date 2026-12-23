# Family → Strategy → Parameter

[**Open the interactive table on netxpert.ch**](https://netxpert.ch/rxjs-vocabulary/) · [Read the Markdown table](RxJS-Family-Strategy-Parameter.md) · [Download the interactive HTML table](https://github.com/hansschenker/rxjs-vocabulary/raw/refs/heads/main/family-strategy-parameter/RxJS-Family-Strategy-Parameter.html) · [First Principles Vocabulary](../README.md)

**RxJS 7.8.2 · 11 families · 55 strategies · 15 parameter categories**

A reader can ask, “Where else does this parameter appear?” A language model given the same table can ask, “Which row fits this intention, and what do I still need to know?” The relationships between the three columns make both questions possible.

Choose **Families** for the overview, **Strategies** to compare behaviors or **Parameters** to see the details. The table works offline. Its links to the Strategy Atlas need a network connection.

## One table, two uses

| Vocabulary | Human reading the table | LLM using the table as context |
| --- | --- | --- |
| Family | Find the responsibility that matters. | Narrow the search to strategies that address that responsibility. |
| Strategy | Compare what happens when a new event arrives. | Match the required behavior to a family-qualified identifier. |
| Parameter | See which choices can change while the strategy stays the same. | Bind a role to a concrete value, function or source. Identify missing choices. |
| Relationships | Follow a parameter across families to discover where its meaning changes. | Check whether another row also fits and identify the question that separates them. |

## For humans, an overview

**What happens to the sixth value?** In the HTML table, filter by `n` (Counts). Compare `BND.Count` and `LIF.Take`. Both can use `n = 5`. Predict what the fifth value closes before reading the last column below.

Suppose each example subscribes independently to a source that sends 1 through 6 in order and then completes.

| Choice | What does five mean? | What does the subscriber receive? |
| --- | --- | --- |
| `BND.Count` with `bufferCount(5)` | Close a batch after five values. | `[1, 2, 3, 4, 5]` at the fifth value. The sixth starts a new batch. Source completion releases `[6]`, then the output completes. |
| `LIF.Take` with `take(5)` | Close this subscription after five values. | Five individual values, then completion at the fifth. The sixth never reaches this subscriber. |

The count alone cannot tell you what ends. The family tells you whether you are controlling a group or a lifetime. Now change just the start interval to get `bufferCount(5, 2)`. Which groups contain the fifth value?

<details>
<summary>Check your prediction</summary>

Groups start at values 1, 3 and 5. All three contain 5. The first group fills immediately on that value. When the source completes after 6, the two remaining groups release `[3, 4, 5, 6]` and `[5, 6]`.

</details>

## For LLMs, knowledge compression

> Save every edit in arrival order. Start the next save only when the preceding save completes.

The table lets a model express that requirement compactly as **`CON.Queue` with `sel = save`**. A reviewer can inspect each decision.

1. **Family.** The question concerns new work arriving while earlier work is active. Choose Concurrency (`CON`).
2. **Strategy.** Every edit must wait its turn. Overlap would allow simultaneous saves, latest would replace active work, and ignore would discard arrivals while busy. Choose `CON.Queue`.
3. **Parameter.** Each input is an edit. The selector `save` describes a Branch for that edit. If the inputs were already Branch descriptions, the same row would point to `src$` and `concatAll()`.
4. **Implementation.** With an edit source and a selector, the candidate is `edits$.pipe(concatMap(save))`.

### Verify the decision

Connect once. Each save starts on subscription and uses its own unshared Branch. The edit source and the save Branches supply the timing.

| Time | Event | Expected behavior |
| --- | --- | --- |
| 0 ms | Edit A arrives. | Start A. |
| 5 ms | Edit B arrives. | Queue B. The selector has only run for A. |
| 10 ms | A reports progress. | Forward the progress value. B still waits. |
| 20 ms | A completes. | Call `save(B)` and connect its Branch. |

A progress value and a completion signal have different jobs. If the subscriber disconnects at 15 ms, the active connection closes and B never starts. Stopping an external write depends on the producer’s teardown. An unhandled error also ends this workflow and discards queued edits. If edits must survive failures or disconnection, the requirement needs an explicit recovery or persistence decision.

Try this prompt with the [Markdown table](RxJS-Family-Strategy-Parameter.md).

> Choose a family and strategy. Bind each parameter to the intention. Explain which event admits the next item. State any unresolved choices about failure, cancellation and sharing. Predict one trace that could disprove the choice.

## From a compact idea to a checked workflow

An [Essential Statement](https://github.com/hansschenker/rxjs-cse-glossary/blob/main/ESSENTIAL-STATEMENTS.md#knowledge-for-humans-and-llms) expresses a principle. The table connects responsibilities, behaviors and parameter roles. A [Reactive Knowledge Unit for concatMap](https://github.com/hansschenker/rxjs-rku/blob/4494e243bbf789bbc81b0a99f9bc440654816d3f/cards/concatMap.md) supplies the detailed contract against which to check the prediction.

Here, *knowledge compression* means preserving useful relationships in a short representation that a model can consult. The table leaves out details such as overloads and teardown behavior. Its rows guide selection. A trace or test checks the resulting workflow.

## Essential Statements

> What serves the human as a knowledge overview serves the LLM as knowledge compression.

> Humans and LLMs can share the same knowledge representation while making different use of it.

These statements grew from Hans Schenker’s observation about the two uses of the table in discussion with ChatGPT (OpenAI). The table combines the [First Principles Vocabulary](../README.md) and [Strategy Atlas](https://github.com/hansschenker/rxjs-55-strategies/blob/0591956ba102c175d6568531b8a88ee945e7411e/STRATEGIES.md).
