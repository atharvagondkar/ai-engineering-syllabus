---
title: NULL semantics and 3NF data modelling before AI scale
group: TRACK C — AI Engineering (builder track)
order: 464
---
# NULL semantics and 3NF data modelling before AI scale

> C2. Data engineering for AI [P1/L2–L3]

## Definition

NULL is SQL's marker for a missing or unknown value; it is not zero, not an empty string, and not equal to anything, including another NULL. Third normal form (3NF) is a discipline for structuring relational tables so that every non-key attribute depends on the primary key, the whole key, and nothing but the key. Together they are the foundations AI pipelines inherit: three-valued NULL logic governs filters, joins and aggregates, while normalisation, keys and constraints determine whether features, retrieval metadata and evaluation labels stay consistent as data grows. Modelling debt here does not stay in the database; it silently corrupts training sets, vector-store metadata and ground-truth labels at scale.

## Intuition

Think of NULL as "the form was left blank", not "the answer was no". Asking whether a blank equals another blank is unanswerable, so SQL returns a third truth value, UNKNOWN, alongside TRUE and FALSE. Most bugs come from forgetting it: an exhaustive-looking filter quietly drops rows, and a negation excludes unknowns from both sides. Normalisation's intuition is equally plain: store each fact once, in the table whose key it describes. Copy a customer's city onto every order row and a missed update creates two contradictory truths, which any feature built from that column inherits. 3NF gives each update exactly one home.

## How it works / Formal theory

SQL predicates evaluate under three-valued logic. For a comparison involving NULL, the result is UNKNOWN, except for the dedicated tests `IS NULL` and `IS NOT NULL`. The connectives behave as follows: `TRUE AND UNKNOWN` is UNKNOWN, `FALSE AND UNKNOWN` is FALSE, `TRUE OR UNKNOWN` is TRUE, `FALSE OR UNKNOWN` is UNKNOWN, and `NOT UNKNOWN` is UNKNOWN. A `WHERE` clause keeps only rows where the predicate is TRUE, so UNKNOWN rows are discarded exactly as FALSE rows are. This is why `WHERE status <> 'closed'` excludes rows whose status is NULL, even though intuition says "not closed" should include them.

Joins follow the same rule: an equality join condition `a.id = b.id` is never TRUE when either side is NULL, so NULL keys never match, even each other. Outer joins then manufacture NULLs for unmatched rows, which later filters may accidentally remove, turning a left join back into an inner join. Aggregates split three ways: `COUNT(*)` counts rows, `COUNT(col)` counts non-NULL values, and `SUM`, `AVG`, `MIN` and `MAX` ignore NULL inputs entirely. Hence `AVG(x)` divides by the count of known values, not the row count, and `SUM` over an all-NULL group returns NULL, not zero. The `IN` operator is a notorious trap: `x NOT IN (SELECT y FROM t)` returns no rows at all if the subquery contains any NULL, because the predicate can never be proven TRUE.

Normalisation is defined through functional dependencies. A dependency $X \rightarrow Y$ means the value of attribute set $X$ determines $Y$. First normal form (1NF) requires atomic values, no repeating groups, and a key for every row. Second normal form (2NF) removes partial dependencies, where a non-key attribute depends on only part of a composite key. Third normal form (3NF) additionally removes transitive dependencies, where a non-key attribute depends on another non-key attribute. Formally, a relation is in 3NF if for every non-trivial dependency $X \rightarrow A$, either $X$ is a superkey or $A$ is part of some candidate key. Keys and constraints enforce the model: primary keys forbid NULL and duplicates, foreign keys forbid orphan references, `UNIQUE` constraints in most engines still permit multiple NULLs, and `CHECK` constraints pass on UNKNOWN unless written carefully, so `CHECK (age >= 0)` does not reject a NULL age.

## Diagram

```text
Messy table (one row per order, facts repeated)
orders(order_id, customer_id, customer_city, product_id,
       product_name, qty, discount_pct)   <- discount may be NULL

3NF decomposition (each fact stored once)
customers(customer_id PK, customer_city)
products (product_id PK, product_name)
orders   (order_id PK, customer_id FK, product_id FK,
          qty, discount_pct NULL = unknown, not 0)

NULL logic:  WHERE discount_pct <> 0
  discount 10  -> TRUE    -> kept
  discount 0   -> FALSE   -> dropped
  discount NULL-> UNKNOWN -> dropped (silently!)
```

## Worked example

Consider a hypothetical feature pipeline computing average discount per customer from 10,000 orders, of which 3,000 have NULL discount because a legacy checkout never recorded it. Suppose the 7,000 known discounts average 10 per cent. `AVG(discount_pct)` returns 10, dividing the sum by 7,000. If an analyst instead computes `SUM(discount_pct) / COUNT(*)` the result is 7 per cent, treating unknowns as zeros. Neither is automatically correct: the first assumes missingness is random, the second assumes missing means no discount. If the legacy channel in fact never offered discounts, 7 per cent is right and the naive average overstates generosity by roughly 43 per cent relative, which then leaks into a churn feature. The fix is semantic, not syntactic: decide what NULL means in this column, backfill or coalesce explicitly with `COALESCE(discount_pct, 0)` only if that meaning is justified, and record the decision. The same table normalised to 3NF also prevents a second hypothetical error: if customer city were stored on orders and 2 per cent of rows carried a stale city, a region feature would disagree with the customer dimension for those rows, and a retrieval filter on region metadata would misfile documents derived from them.

## Comparisons & trade-offs

| Approach | Strength | Cost or risk | Prefer when |
|---|---|---|---|
| Strict 3NF OLTP model | One home per fact; updates cannot diverge | More joins at read time | Source-of-truth operational data |
| Denormalised feature table | Fast, simple reads for training and serving | Duplication must be rebuilt, not hand-edited | Derived, regenerable AI datasets |
| NULL for unknown | Honest; aggregates skip unknowns | Three-valued logic surprises | Genuinely missing values |
| Sentinel values (0, 'unknown') | Simple two-valued filters | Pollutes averages and joins; ambiguous meaning | Rarely; only with documented semantics |
| `NOT IN` subquery | Reads naturally | Returns nothing if list contains NULL | Avoid; use `NOT EXISTS` instead |

## Failure modes & traps

The classic traps are filtering with `<>` or `NOT IN` and losing NULL rows, adding a `WHERE` condition on the nullable side of a left join and silently converting it to an inner join, and averaging with the wrong denominator. In AI systems these compound: evaluation labels with NULL outcomes dropped by a filter inflate measured accuracy, because the hardest, unlabelled cases vanish from the denominator. Retrieval metadata copied into a vector store without keys cannot be reconciled when the source changes, so deleted or reclassified documents keep surfacing. Other traps include assuming `UNIQUE` prevents duplicate NULL emails, assuming `CHECK` rejects NULL, grouping by a nullable column and forgetting NULL forms its own group, and joining on nullable natural keys instead of surrogate keys. Finally, over-normalising analytical tables, or letting transitive dependencies creep back via "convenience" columns, both degrade the pipeline: normalise the source, denormalise only derived copies.

## Interview follow-ups

**1. Why does `WHERE col <> 'x'` miss rows, and how do you fix it?** Because for NULL rows the comparison is UNKNOWN and `WHERE` keeps only TRUE. Fix with `WHERE col IS DISTINCT FROM 'x'` where supported, or `WHERE col <> 'x' OR col IS NULL`, after deciding whether unknowns belong in the result.

**2. What is the difference between `COUNT(*)` and `COUNT(col)`?** The first counts rows; the second counts non-NULL values of the column. Their difference is exactly the NULL count, which is a useful data-quality signal.

**3. Normalise an orders table carrying customer and product attributes.** Identify dependencies: order determines customer and product; customer determines city; product determines name. Move city to a customers table and name to a products table keyed by their identifiers, leaving foreign keys on orders, which removes transitive dependencies and reaches 3NF.

**4. When would you deliberately denormalise for AI?** For derived feature or training tables that are rebuilt from the normalised source on a schedule, where read speed and point-in-time correctness matter and nobody edits the copy by hand.

**5. How can NULL handling corrupt an evaluation set?** If unlabelled or failed cases carry NULL labels and a filter drops them, metrics are computed only over easy, labelled cases, overstating quality. Report coverage alongside accuracy and keep an explicit unknown bucket.

## Mastery check

- Explain three-valued logic and the `NOT IN` trap in two minutes, with an example.
- Take a messy table, list its functional dependencies, and decompose it to 3NF, naming each key and constraint.
- Given a feature query, find every place a NULL could change the result and state the intended semantics for each.
- Describe how you would audit label coverage so NULL outcomes cannot inflate an evaluation metric.

## Sources

- Source: Sreevani Pedaballi — https://www.linkedin.com/posts/sreevani-pedaballi-81736516_the-hidden-power-of-null-in-data-engineering-activity-7459101876106559488-eu6p
