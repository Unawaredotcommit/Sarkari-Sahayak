# Dataset and Evaluation Analysis

This document records a structural audit of the CSV files and the retrieval evaluation included in the repository. Counts below were calculated from the files in this repository snapshot; they are not live counts from myScheme.

## Source CSV

`data/updated_data.csv` contains **3,400 rows and 11 columns**.

The columns are:

- `scheme_name`
- `slug`
- `details`
- `benefits`
- `eligibility`
- `application`
- `documents`
- `level`
- `schemeCategory`
- `Unnamed: 9`
- `tags`

`Unnamed: 9` is entirely empty and is removed by the notebook. The remaining missing-value counts in the raw file are:

| Field | Missing rows |
| --- | ---: |
| `application` | 2 |
| `documents` | 11 |
| `tags` | 29 |

The counts overlap by one row. The notebook drops every row containing any missing value after removing `Unnamed: 9`, leaving **3,359 rows**. This means **41 rows are removed**.

### Data-quality observations

- The raw file contains **three exact duplicate rows** (three extra copies when using pandas' `duplicated()` count).
- The duplicate records belong to two scheme IDs: `eogu` appears three times and `vcy` appears twice.
- After the notebook's missing-value filter, there are **3,356 unique scheme IDs and 3,356 unique scheme names**.
- The cleaned source rows contain 530 Central-level records and 2,829 State-level records.
- There are 209 distinct `schemeCategory` values among the retained rows.

The current `dropna(how="any")` rule is strict: a missing tag is enough to discard an otherwise populated scheme record. A more resilient preprocessing approach would treat optional metadata separately from required scheme content, retain records with missing tags, and normalize missing optional fields to empty strings. Exact duplicate source rows should also be removed before section expansion. Any repeated `slug` with non-identical content should be reviewed rather than automatically merged.

## Ingest-ready CSV

`data/schemes_compact_cleaned_merged_chunked.csv` contains **16,795 rows and six columns**:

- `document_text`
- `scheme_id`
- `scheme_name`
- `government_level`
- `sparse_text`
- `section`

There are no missing values in these six columns. The section distribution is balanced:

| Section | Rows |
| --- | ---: |
| `details` | 3,359 |
| `benefits` | 3,359 |
| `eligibility` | 3,359 |
| `application` | 3,359 |
| `documents` | 3,359 |
| **Total** | **16,795** |

The file contains 3,356 unique `scheme_id` values. There are **16,780 unique `(scheme_id, section)` pairs**. Of those pairs:

- 16,770 have one row.
- Five have two rows.
- Five have three rows.

The repeated rows are a consequence of the duplicate source records. They create **15 extra section rows** beyond the 16,780 unique scheme-section pairs. The retriever deduplicates scheme discovery results by `scheme_id`, but a section-specific filter may still see more than one row for a duplicated scheme-section pair.

The `government_level` values in the ingest-ready file account for 2,650 Central rows and 14,145 State rows. These are section-row counts, not counts of distinct schemes.

### Text-size profile

| Field | Median characters | Mean characters | Maximum characters |
| --- | ---: | ---: | ---: |
| `document_text` | 574 | 783.1 | 17,055 |
| `sparse_text` | 143 | 150.6 | 378 |

The maximum `document_text` length is much larger than the median. Very long section records may increase prompt size and retrieval/reranking cost. The current notebook creates one row per source field; it does not split long fields into smaller semantic sub-chunks.

## Cleaning pipeline

The notebook performs these operations:

1. Loads `updated_data.csv`.
2. Removes the entirely empty `Unnamed: 9` column.
3. Drops every row containing a missing value.
4. Normalizes Unicode and whitespace in the five content fields.
5. Builds `sparse_text` from scheme name, category, government level, and tags; it lowercases the text and removes punctuation.
6. Creates one retrieval row for each of the five content sections.
7. Writes `schemes_compact_cleaned_merged_chunked.csv`.

The notebook does not currently deduplicate the source records or split unusually long section text. The output counts above reflect that behavior.

## Retrieval evaluation snapshot

The repository includes ten golden queries in `voice/eval/retrieval-evals/golden_eval_set.jsonl` and a stored result file at `voice/eval/retrieval-evals/eval_results.json`.

The stored average metrics are:

| Metric | Value |
| --- | ---: |
| Precision@3 | 0.600 |
| Recall@3 | 0.917 |
| Mean Reciprocal Rank (MRR) | 0.950 |
| NDCG@3 | 0.901 |

The stored latency summary is:

| Stage | Mean | Median | p95 / p99 after correction |
| --- | ---: | ---: | ---: |
| Embedding + search | 1,219.8 ms | 732.1 ms | 5,799.9 ms |
| Reranking | 1,126.7 ms | 1,108.3 ms | 1,201.9 ms |
| Total | 2,346.5 ms | 1,844.2 ms | 6,980.9 ms |

The original percentile helper selected an array index using `int(n * percentile) - 1`. With ten observations, that reported the second-largest value for p95/p99 and concealed the largest latency outlier. The helper now uses the nearest-rank method. For a ten-query sample, both p95 and p99 therefore equal the maximum observed value.

### Interpretation and caveats

- The evaluation contains only ten queries. It is a useful smoke-test snapshot, not enough evidence for production retrieval quality.
- Recall@3 is relatively high in this sample, while Precision@3 is lower because the retriever returns up to three candidates even when fewer than three expected results exist.
- The MRR and NDCG values suggest that at least one relevant result is often ranked near the top, but the query set is small and hand-curated.
- The latency outlier for query `q009` dominates the tail. It should be rechecked with repeated runs before attributing it to a stable system characteristic.
- Reranking averages about 1.13 seconds in this snapshot and is a substantial part of the measured latency.
- The stored result is identified in the evaluation script as a pre-multilingual baseline. It should not be presented as a complete evaluation of all nine configured voice languages.
- Measurements depend on Cloudflare, Weaviate, the local machine, network conditions, and model downloads. They are not guaranteed response times.

## Recommended next data/evaluation improvements

1. Deduplicate exact source rows before expanding them into sections.
2. Replace blanket `dropna(how="any")` with field-aware validation so missing optional tags do not discard otherwise useful schemes.
3. Preserve source URLs and a source/update timestamp for each scheme record, if available from the upstream export.
4. Validate duplicate slugs and scheme names before ingestion.
5. Add more golden queries across Central and State schemes, categories, and ambiguous user phrasing.
6. Evaluate native-language queries separately for each configured language, and manually verify the translations and expected scheme IDs.
7. Repeat latency measurements and report sample size, machine, network, model, and percentile method alongside the metrics.
