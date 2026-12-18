# Retrieval Design

## Purpose

The retrieval layer supplies scheme information to the voice assistant. It is designed to find relevant schemes from a multilingual spoken request and then retrieve specific information about a selected scheme without repeating the full search for every follow-up question.

## Scheme discovery

`search_schemes()` in `voice/retrieval/retriever.py` performs the discovery flow:

1. The caller's original-language query is embedded with Cloudflare Workers AI `@cf/baai/bge-m3`.
2. An English query is used for BM25 keyword matching against the normalized `sparse_text` property and for reranking.
3. Weaviate performs hybrid retrieval with `alpha=0.6` (`1.0` is vector-only and `0.0` is keyword-only).
4. The retriever collects up to 15 candidates by default.
5. FlashRank's `ms-marco-MiniLM-L-12-v2` reranks the candidate pool.
6. Results are deduplicated by `scheme_id`, and up to three distinct schemes are returned.

The two-query design lets the dense vector search use the caller's own language while retaining English keyword matching for scheme names and normalized keywords.

## Scheme-specific follow-ups

The assistant exposes five section-specific lookups:

- `check_scheme_details`
- `check_benefits`
- `check_eligibility`
- `check_documents`
- `check_application_process`

Each lookup filters Weaviate by `scheme_id` and the relevant `section`. It does not need a new embedding call. If multiple chunks match the same scheme-section pair, the result is reranked before the requested chunk is returned.

This approach is useful for a conversational flow: first identify a scheme, then retrieve only the specific information the caller asks for.

## Data representation

The ingest-ready CSV stores one document per source-record section. Each row includes:

| Property | Purpose |
| --- | --- |
| `document_text` | Scheme name and section content supplied to the language model. |
| `sparse_text` | Normalized English keywords used by BM25. |
| `scheme_id` | Scheme identifier used for follow-up filters. |
| `scheme_name` | Human-readable scheme name. |
| `government_level` | `Central` or `State`. |
| `section` | One of `details`, `benefits`, `eligibility`, `documents`, or `application`. |

The target Weaviate collection is `SarkariSchemesMultilingual`.

## Voice tools

The six tool definitions and handlers live in `voice/core/tool.py`. Blocking retrieval work is dispatched with `asyncio.to_thread()` so it does not block the voice event loop while the external embedding/search/reranking calls run.

The system prompt in `voice/core/prompt.py` instructs the model to use retrieval results for scheme-specific facts and to ask clarifying questions when the caller's request is unclear or a scheme has not yet been identified. This is a prompt-level grounding strategy; it should not be interpreted as a formal guarantee that a language model can never produce an unsupported statement.

## Language routing

`voice/core/language_router.py` sits between speech recognition and the LLM context aggregator. The configured languages and their Sarvam TTS voices are defined in `voice/core/languages.py`. The router ignores detected utterances shorter than three words before switching language, reducing accidental switches on short acknowledgements.

The configured languages are Hindi, English, Bengali, Gujarati, Kannada, Marathi, Punjabi, Tamil, and Telugu. Tamil currently uses a narration-style voice. Unsupported languages receive a fallback instruction.

## Operational considerations

- The vector store is connected when the retrieval module is imported, so Weaviate must be available before the voice agent starts.
- Each scheme discovery query makes an external Cloudflare embedding request.
- The included evaluation snapshot shows reranking as a substantial part of measured retrieval latency.
- The source dataset contains duplicate records that can create multiple chunks for the same `scheme_id` and section. The retriever deduplicates scheme discovery results, but section filters can still return duplicate source chunks. See [Dataset Analysis](DATASET_ANALYSIS.md).
- The collection must be re-ingested when the dataset or embedding configuration changes.
