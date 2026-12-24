# Fictional Recommendation Rules Demo Specification

> **Fictional demonstration only.** Every service name, mileage value, threshold,
> rule, and example in this document is invented for demonstrating deterministic
> rule matching. Nothing here is manufacturer guidance, maintenance advice, or a
> recommendation for a real vehicle.

## 1. User problem, purpose, and scope

A vehicle owner viewing a demo should be able to see which synthetic inputs
matched a suggestion and why. This document specifies a small, deterministic
example using sample odometer readings and service-history records.

The demo illustrates rule matching and explanation only. It does not assess a
real vehicle, tell an owner what work to perform, or establish actual service
intervals. It uses no live vehicle data.

## 2. Business inputs and outputs

| Input | Status | Definition and handling |
| --- | --- | --- |
| Current odometer reading | Required for mileage rules | A non-negative whole number of **fictional demo miles**, paired with the date it was recorded. Missing or invalid values do not match rules that need the reading. No substitute value is inferred. |
| Service-history list | Optional | A list of synthetic service records, each with a fictional service label and a non-negative whole-number odometer reading. A confirmed empty list is different from a missing list. |
| Latest recorded service reading | Derived when history has valid readings | The greatest valid service-record odometer reading; its difference from the current reading is used by the mileage-since-service rule. If no valid reading exists, that rule cannot be evaluated. |
| Input freshness | Unresolved | No freshness window has been approved. The demo must not invent one. If an input is explicitly marked stale, rules that depend on it are not evaluated and the output identifies the stale input. |
| Contradictory readings | Defined for this demo | If a valid service-record reading exceeds the current odometer reading, mileage-since-service rules are not evaluated and a data-quality notice is shown. Other rules may run only when their required inputs are valid and non-contradictory. |

Invalid values include negative readings, non-integer readings, and unreadable
values. Invalid inputs are identified as invalid, excluded from affected rules,
and are not silently coerced. Whenever an input needed by a rule is missing,
invalid, explicitly stale, or contradictory, the output includes a data-quality
notice naming the input and the affected rules that were skipped. This notice
is shown even when an independent rule can still match; it does not suppress
that independent rule's suggestion. An omitted optional history list is
identified as unavailable and prevents the history-count rule from matching.
If a data issue prevents every rule from being evaluated, the result is an
empty suggestion list with the notice, not a claim that no service is needed.

Each output is a fictional suggestion card containing its exact suggestion
text, its stable suggestion key, the matching demo rule ID or IDs, and the
explanation for each matched rule. An empty list means no configured demo rule
matched the usable sample inputs; it does not imply anything about a real
vehicle.

## 3. Deterministic demo decision table

All values and service descriptions below are fictional and for demonstration
only. “At least” includes equality. Rules are evaluated against the supplied
sample values; there is no prediction or model.

| Rule ID | Condition (fictional demo values) | Boundary | Suggestion key | Exact suggestion text | Explanation shown | Priority |
| --- | --- | --- | --- | --- | --- | ---: |
| `DEMO-MILEAGE-01` | Current sample odometer minus latest valid sample service reading is at least **10,000 fictional demo miles**. | Below 10,000: no match. Equal to or above 10,000: match. | `DEMO-SUGGESTION-A` | “Fictional demo service A — sample suggestion only.” | “This fictional rule matched because the sample odometer is at least 10,000 demo miles above the latest recorded sample service.” | 20 |
| `DEMO-ODOMETER-02` | Current sample odometer is at least **50,000 fictional demo miles**. | Below 50,000: no match. Equal to or above 50,000: match. | `DEMO-SUGGESTION-A` | “Fictional demo service A — sample suggestion only.” | “This fictional rule matched because the sample odometer is at least 50,000 demo miles.” | 10 |
| `DEMO-HISTORY-03` | The supplied, valid sample service-history list contains at least **2 fictional records**. | Fewer than 2: no match. Exactly 2 or more: match. | `DEMO-SUGGESTION-B` | “Fictional demo service B — sample suggestion only.” | “This fictional rule matched because the sample history contains at least two records.” | 30 |

The suggestion key is a stable, fictional identifier assigned in this table;
it is not derived from or compared as suggestion text. The two rules that yield
service A intentionally use the same key, `DEMO-SUGGESTION-A`, to demonstrate
deduplication; they do not represent separate real-world intervals. Rules are
ordered by ascending priority number, then by rule ID for any tie. A rule whose
input is missing, invalid, stale, or contradictory is not considered a match;
the affected input is reported rather than replaced with a default.

## 4. Synthetic examples

All sample values and services in this section are fictional and for
demonstration only.

### No matching rules

Inputs: current sample odometer **30,000 fictional demo miles**; latest sample
service reading **29,500 fictional demo miles**; one valid fictional history
record; no input marked stale.

Result: no suggestion cards. The mileage difference is 500 fictional demo
miles, the current reading is below 50,000, and the history contains fewer
than two records. This is only “no configured demo rule matched,” not a
real-vehicle assessment.

### Multiple matching rules, including a duplicate

Inputs: current sample odometer **50,000 fictional demo miles**; latest sample
service reading **39,999 fictional demo miles**; two valid fictional history
records; no input marked stale or contradictory.

Matches: `DEMO-ODOMETER-02` (priority 10), `DEMO-MILEAGE-01` (priority 20),
and `DEMO-HISTORY-03` (priority 30). The output contains two cards, in this
order:

1. “Fictional demo service A — sample suggestion only.” One card represents
   both matching service-A rules, keeps both rule IDs, and shows both matching
   explanations.
2. “Fictional demo service B — sample suggestion only.” The card shows
   `DEMO-HISTORY-03` and its explanation.

The first card is ordered by the highest-priority matching rule that produced
its suggestion key.

### Missing required input while an independent rule matches

Inputs: current sample odometer is missing; the sample history contains two
valid fictional records. The mileage rules cannot be evaluated because their
required odometer input is missing. `DEMO-HISTORY-03` is independent of that
input and matches.

Result: one “Fictional demo service B — sample suggestion only.” card with key
`DEMO-SUGGESTION-B`, rule ID `DEMO-HISTORY-03`, and its documented explanation.
The output also includes a data-quality notice stating that the current
odometer is missing and `DEMO-MILEAGE-01` and `DEMO-ODOMETER-02` were skipped.
The notice does not hide the history-based suggestion.

### Threshold boundary check

For `DEMO-ODOMETER-02`, **49,999 fictional demo miles** is below the threshold
and does not match; **50,000** is equal and matches; **50,001** is above and
matches. These are synthetic boundary examples, not vehicle guidance.

## 5. Duplicate handling and traceability

Each rule has a stable rule ID and the table assigns it a suggestion key.
Deduplication compares these keys exactly, not suggestion text. Rules with the
same key create one visible card, not repeated cards; the card retains every
matched rule ID and corresponding explanation, so deduplication does not hide
why the suggestion appeared. Rules with different keys remain separate cards
even if their text happens to be identical. Cards follow the priority of their
highest-priority matching rule; ties use rule ID.

## 6. Assumptions, non-goals, and open PO decisions

### Assumptions used only by this example

- Readings and service-history entries are synthetic inputs supplied for the
  demonstration.
- Mileage differences are calculated only when both readings are valid and
  non-contradictory.
- A confirmed empty history is a valid list with zero records; an omitted list
  is unknown and cannot satisfy the history-count rule.
- The displayed rule order and suggestion keys are part of this example, not a
  selected production algorithm.

### Non-goals

- No real-world automotive, maintenance, or vehicle-safety advice.
- No manufacturer intervals or implied endorsement of a service interval.
- No live vehicle, manufacturer, or external data lookup.
- No AI/model, prediction, accuracy claim, production algorithm, framework,
  database, API, language, dependency, or test-runner selection.

### Unresolved PO decisions

- Whether the demo needs a freshness window, and how input age should be
  measured. Until decided, no age-based staleness is inferred.
- Whether the UI should block all suggestions or only affected rules when
  required data is missing, invalid, stale, or contradictory. This example
  suppresses only affected rules and displays a data-quality notice; confirm
  that behavior before implementation.
- Whether the synthetic rule set, priorities, and repeated service-A key are
  acceptable for the demo. They exist to demonstrate boundary, ordering, and
  deduplication behavior and must not be presented as real service guidance.
- Whether fractional odometer readings or dates without a timezone should be
  accepted. This example uses whole-number readings and does not compare dates.

## 7. DEMO-2 acceptance-criteria traceability

| DEMO-2 acceptance criterion | Specification sections |
| --- | --- |
| Define inputs and outputs in plain business terms and list what the demo will not do. | 1, 2, and 6 |
| Provide a small deterministic table with clearly fictional conditions, output messages, and explanations. | 3 |
| Define below, equal, and above boundaries, plus missing, invalid, stale, or contradictory input behavior. | 2 and 3; threshold examples in 4 |
| State how multiple matches are ordered/grouped and duplicates avoided; record undecided behavior as open questions. | 3, 4, 5, and 6 |
| Keep the deliverable stack-neutral Markdown without selecting AI, technology, external data, or production algorithms. | 1 and 6 |
