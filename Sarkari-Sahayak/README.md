<div align="center">

# Sarkari Sahayak

**A multilingual voice assistant for discovering Indian government welfare schemes.**

Ask about support for education, farming, healthcare, pensions, livelihoods, and other needs in a natural conversation. The primary implementation is a phone-oriented voice agent backed by a searchable collection of scheme information.

</div>

---

## What the project does

Sarkari Sahayak is designed to make government welfare information easier to discover and understand, especially for people who may find text-heavy portals difficult to use.

A caller speaks to the assistant over a phone connection. The system transcribes the caller's speech, identifies the language, searches a structured scheme knowledge base, and speaks a concise response. It can help a caller:

- Discover schemes relevant to a need or situation.
- Understand a scheme's purpose and benefits.
- Check the eligibility information recorded in the dataset.
- Find the documents listed for an application.
- Understand the application process described in the dataset.
- Ask follow-up questions about a scheme already identified in the conversation.

The assistant is designed to keep answers grounded in retrieved scheme records. Users should still confirm current eligibility, amounts, dates, and application procedures on the relevant official scheme page before acting.

## Main capabilities

- **Phone-oriented voice interaction:** Twilio can connect a phone number to LiveKit through SIP. The caller does not need to use the web interface.
- **Multilingual speech:** Sarvam Saaras performs speech-to-text and language detection. Sarvam Bulbul generates spoken responses.
- **Nine configured languages:** Hindi, English, Bengali, Gujarati, Kannada, Marathi, Punjabi, Tamil, and Telugu.
- **Language switching:** The language router can change the response language and TTS voice during a call when a supported language is detected.
- **Hybrid scheme retrieval:** Multilingual dense embeddings are combined with English keyword search in Weaviate.
- **Reranking:** FlashRank reranks retrieved candidates before the assistant selects schemes to present.
- **Focused follow-ups:** Dedicated tools retrieve a scheme's overview, benefits, eligibility, documents, or application section by `scheme_id`.
- **Resumable ingestion:** Scheme records are loaded in batches and ingestion progress is checkpointed.
- **Retrieval evaluation:** A small golden query set and an evaluation script measure Precision@K, Recall@K, MRR, NDCG, and latency.

## How a voice interaction works

1. A caller connects through a phone number and Twilio SIP integration.
2. LiveKit places the audio in a room consumed by the Pipecat voice pipeline.
3. Silero VAD and Pipecat turn handling identify speech turns.
4. Sarvam Saaras transcribes speech and provides a language label.
5. `LanguageRouter` selects the corresponding supported TTS voice and adds a reply-language instruction to the LLM context.
6. Groq runs the language model and invokes one of the scheme tools when scheme information is needed.
7. The retrieval layer searches Weaviate using the caller's original-language query for dense retrieval and an English query for keyword retrieval and reranking.
8. The selected scheme information is returned to the model, which produces a short response.
9. Sarvam Bulbul converts the response to speech and LiveKit returns the audio to the caller.

See the [voice architecture walkthrough](voice/sarkari-sahayak-voice-architecture.html) and [architecture diagram](docs/architecture.svg) for more detail.

## Retrieval design

The voice assistant exposes six tools from `voice/core/tool.py`:

| Tool | Purpose |
| --- | --- |
| `search_schemes` | Find schemes related to a caller's need. Returns up to three distinct scheme IDs. |
| `check_scheme_details` | Retrieve the overview/details section for a selected scheme. |
| `check_benefits` | Retrieve the benefits section. |
| `check_eligibility` | Retrieve the eligibility section. |
| `check_documents` | Retrieve the documents section. |
| `check_application_process` | Retrieve the application steps. |

For scheme discovery, the retriever embeds the caller's original words with Cloudflare Workers AI `bge-m3`. Weaviate combines dense vector retrieval with BM25 keyword search over normalized English keywords. The current hybrid weight is `alpha=0.6`. FlashRank reranks the candidate pool, after which duplicate results are removed by `scheme_id`.

Follow-up tools use a Weaviate filter on `scheme_id` and `section`, rather than repeating a full vector search. This is intended to reduce unnecessary embedding and reranking work for a known scheme.

More detail is in [Retrieval Design](docs/RETRIEVAL_DESIGN.md).

## Dataset

The repository includes two CSV files and the notebook used to prepare the retrieval dataset:

| File | Purpose |
| --- | --- |
| `data/updated_data.csv` | Source dataset snapshot containing scheme names, descriptions, benefits, eligibility, application information, documents, level, categories, and tags. |
| `data/compact_data_cleaning_chunked_sections.ipynb` | Cleans the source records and converts five information fields into separate retrieval documents. |
| `data/schemes_compact_cleaned_merged_chunked.csv` | Ingest-ready dataset used by the voice retrieval pipeline. |

The included processed file has **16,795 section records** across **3,356 unique scheme IDs**. It contains five section types: `details`, `benefits`, `eligibility`, `application`, and `documents`. The source cleaning notebook currently retains three exact duplicate source rows; see the [dataset analysis](docs/DATASET_ANALYSIS.md) for the counts and implications.

The data is a snapshot, not a live connection to government portals. Scheme rules can change. The assistant should not be treated as an official eligibility decision or application service.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Voice orchestration | Pipecat, Silero VAD |
| Realtime audio and telephony | LiveKit Cloud, Twilio SIP |
| Speech-to-text | Sarvam AI Saaras `saaras:v4` |
| Text-to-speech | Sarvam AI Bulbul `bulbul:v4-flash` |
| Language model | Groq `openai/gpt-oss-20b` |
| Embeddings | Cloudflare Workers AI `@cf/baai/bge-m3` |
| Vector database | Weaviate |
| Reranking | FlashRank `ms-marco-MiniLM-L-12-v2` |
| Data preparation | pandas, Jupyter Notebook, LangChain CSV loader |
| Web interface prototype | React, Vite, Tailwind CSS, Motion |

## Getting started

### Requirements

- Python 3.11 or newer.
- Docker for local Weaviate.
- API credentials for Groq, Sarvam AI, Cloudflare Workers AI, and LiveKit Cloud.
- Twilio credentials and a configured SIP connection if you want to connect a real phone number.

### 1. Clone the repository

Replace the URL with the HTTPS URL of the repository you create on GitHub:

```bash
git clone https://github.com/<your-username>/Sarkari-Sahayak.git
cd Sarkari-Sahayak
```

Run Python commands from the repository root so the `voice` package imports resolve correctly.

### 2. Create a Python environment and install dependencies

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install the locked voice dependencies:

```bash
python -m pip install -r voice/requirements.txt
```

`voice/requirements.in` contains the direct dependencies. If dependencies change, regenerate `voice/requirements.txt` with the `uv pip compile` command documented at the top of `voice/requirements.in`.

### 3. Configure environment variables

Create `voice/.env` from the example file:

```powershell
# Windows PowerShell
Copy-Item voice/.env.example voice/.env
```

```bash
# macOS / Linux
cp voice/.env.example voice/.env
```

Fill in the required values:

| Variable | Used for |
| --- | --- |
| `LIVEKIT_API_KEY` | LiveKit authentication |
| `LIVEKIT_API_SECRET` | LiveKit token generation |
| `LIVEKIT_URL` | LiveKit server URL |
| `GROQ_API_KEY` | LLM requests |
| `SARVAM_API_KEY` | Speech recognition and synthesis |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Workers AI account |
| `CLOUDFLARE_API_TOKEN` | Cloudflare Workers AI authentication |
| `WEAVIATE_HOST` | Local Weaviate host; defaults to `localhost` |

Do not commit `voice/.env` or any real API keys.

### 4. Start Weaviate

The default configuration expects a local Weaviate instance. For local development, run:

```bash
docker run -d --name weaviate \
  -p 8080:8080 -p 50051:50051 \
  -v weaviate_data:/var/lib/weaviate \
  -e PERSISTENCE_DATA_PATH=/var/lib/weaviate \
  -e CLUSTER_HOSTNAME=node1 \
  -e AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true \
  cr.weaviate.io/semitechnologies/weaviate:1.40.0
```

This local-development configuration enables anonymous access. Do not expose these ports publicly without configuring authentication and network restrictions.

### 5. Ingest the dataset

From the repository root, run:

```bash
python -m voice.retrieval.ingest
```

The ingestion process reads `data/schemes_compact_cleaned_merged_chunked.csv`, creates embeddings through Cloudflare Workers AI, and writes the documents to the `SarkariSchemesMultilingual` Weaviate collection in batches. Progress is saved under `data/` so an interrupted run can resume. To restart ingestion from the beginning:

```bash
python -m voice.retrieval.ingest --reset-progress
```

### 6. Start the voice agent

```bash
python -m voice.main
```

The agent connects to the configured LiveKit room `support-room`. A complete phone call also requires the external LiveKit/Twilio SIP configuration; starting the Python process alone does not provision a phone number.

## Web interface status

`frontend/` contains a React/Vite interface prototype. It can be started separately:

```bash
cd frontend
npm install
npm run dev
```

The interface sends text messages to `VITE_API_URL` (default `http://localhost:8000`) at `/chat`. **A compatible, working `/chat` backend is not provided by the current repository snapshot.** `voice/voice_server.py` exposes `/token`, `/ws`, and `/health`, not `/chat`. The files in `chatbot/` reference missing modules and an older retrieval setup, so they should be treated as incomplete/legacy code rather than a supported chat backend.

The microphone control, language controls, and some example UI elements are also placeholders; they do not currently provide complete browser-based speech interaction.

## Evaluation

The repository includes a ten-query retrieval evaluation snapshot at `voice/eval/retrieval-evals/eval_results.json`, a golden query set, and an evaluation script. The stored snapshot reports:

| Metric | Stored average |
| --- | ---: |
| Precision@3 | 0.600 |
| Recall@3 | 0.917 |
| MRR | 0.950 |
| NDCG@3 | 0.901 |

These are results from a small offline retrieval set, not a production benchmark or a multilingual end-to-end voice evaluation. The latency figures depend on external API/network conditions. See [Dataset and Evaluation Analysis](docs/DATASET_ANALYSIS.md) for caveats, including the percentile calculation correction.

To run the evaluation, Weaviate must be running and populated with the expected collection:

```bash
PYTHONPATH=. python voice/eval/retrieval-evals/evaluate_retrieval.py
```

## Current limitations and security considerations

- The included scheme data is a static snapshot and has no scheduled refresh pipeline.
- The dataset contains duplicate source records and the current notebook drops rows with any missing field, including missing tags. Review the data audit before using it for a new ingestion.
- The language router has nine configured languages, but live voice quality has not been verified here with native speakers in every language.
- The voice pipeline uses the fixed room name `support-room`; this is not a multi-caller production design.
- `voice/voice_server.py` has an unauthenticated token endpoint and permissive CORS. It is a development helper, not a production-ready public API.
- Retrieval latency includes external embedding calls and local reranking; the included measurements show that reranking is a significant part of response time.
- The web chat backend is incomplete, as described above.
- The project does not provide an official eligibility determination. Always verify details with the relevant government source.

## Repository structure

```text
Sarkari-Sahayak/
├── data/
│   ├── updated_data.csv
│   ├── compact_data_cleaning_chunked_sections.ipynb
│   └── schemes_compact_cleaned_merged_chunked.csv
├── docs/
│   ├── architecture.dot
│   ├── architecture.svg
│   ├── architecture.png
│   ├── schema.svg
│   ├── schema.png
│   ├── RETRIEVAL_DESIGN.md
│   └── DATASET_ANALYSIS.md
├── frontend/                 # React/Vite interface prototype
├── chatbot/                  # Incomplete legacy chat backend files
├── voice/
│   ├── core/                 # Pipeline, prompt, language router, tools, config
│   ├── retrieval/             # Weaviate, embeddings, ingestion, search, reranking
│   ├── services/              # Sarvam STT/TTS and Groq LLM setup
│   ├── eval/retrieval-evals/  # Golden set, evaluation script, stored results
│   ├── main.py
│   ├── voice_server.py
│   ├── requirements.in
│   ├── requirements.txt
│   └── .env.example
└── LICENSE
```

## License and data source

The software is distributed under the MIT License; see [LICENSE](LICENSE). The original copyright and licence notice is retained in that file.

The scheme dataset is identified in the project materials as originating from [myScheme](https://www.myscheme.gov.in/). Check the source portal for the latest scheme information and applicable terms before redistribution or use.
