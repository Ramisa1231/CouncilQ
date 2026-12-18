# CouncilQ

CouncilQ is a read-only Python prototype for finding City of Adelaide service information and policy documents. It implements the retrieval stage of a retrieval-augmented generation (RAG) system.

For common waste-service questions, CouncilQ returns prewritten guidance and official links. For policy questions, it searches locally indexed PDFs and returns document titles, page numbers and links. The API also includes matching passages in `sources[].snippet` when available.

**Development is paused.** The current version does not generate policy explanations with an LLM. An `answered` status means the system found a source or a prepared response. It does not establish that the source answers the question.

## How retrieval works

```text
user question
-> policy/safety check
-> trusted source seed lookup for known service questions
-> document RAG fallback with deterministic query expansion
-> dense vector search when vector_db.json is available
-> lexical search over vector records or extracted pages
-> RRF fusion, reranking, and extractive context compression
-> citation checks and formatted source list
```

Retrieval events are also logged to `data/indexes/retrieval_logs.jsonl` for debugging and benchmark triage.

## Implemented features

CouncilQ currently contains:

- Product specs, requirements, user stories, and evaluation plans.
- Google ADK entry point: `agent.py`.
- FastAPI endpoint: `POST /ask`.
- Central policy checks for prompt injection, PII, and unsafe tool calls.
- Trusted City of Adelaide source seeds in `data/seeds/trusted_sources.json`.
- Offline City of Adelaide PDF ingestion and `vector_db.json` document retrieval.
- Retrieval and answer eval scripts.
- Deterministic pytest coverage for policy, retrieval, API, workflow, ingestion, and vector DB behavior.

## Known limitations and next steps

- **Answer generation.** Use retrieved passages to draft answers and check each claim against its cited page. Current checks cover source domains and PDF page references.
- **Relevance.** Weak matches can produce unrelated citations. For example, a question about the Privacy Policy returned an asset acquisition guideline when the privacy document was absent. Add a relevance threshold and return `unsupported` when evidence is insufficient.
- **Clarification.** Masking a street address can cause the assistant to ask for it again. Preserve whether an address was supplied without retaining the address itself.
- **Evaluation.** The five retrieval benchmark cases cover waste services. The separate PDF smoke prompts need broader automated checks. The API test for document page sources can fail when local PDFs are present because real results can override the test fixture.

CouncilQ does not submit forms, log in to council systems or take account actions.

## Architecture

```mermaid
flowchart LR
  U["User request or JSON event"] --> N["normalize_event"]
  N --> P["policy_screen"]
  P -->|blocked| RB["respond_blocked"]
  P -->|requires_human_approval| H["request_human_approval"]
  H -->|human_approved| HA["respond_human_approved"]
  H -->|human_rejected| HR["respond_human_rejected"]
  P -->|continue| R["retrieve_sources"]
  R --> S["trusted source seed lookup"]
  R --> Q["document query expansion"]
  Q --> V["dense vector search<br/>(when vector_db.json exists)"]
  Q --> L["lexical search<br/>(vector records or extracted pages)"]
  V --> F["RRF fusion"]
  L --> F
  F --> K["rerank + compress context"]
  S --> G["citation checks"]
  K --> G
  G -->|answered| RA["respond_answered"]
  G -->|clarification_required| RC["respond_clarification_required"]
  G -->|unsupported| RU["respond_unsupported"]
```

Runtime modules:

```text
app/
|-- answer.py
|-- api.py
|-- context_compression.py
|-- document_ingestion.py
|-- grounding.py
|-- policy.py
|-- query_rewrite.py
|-- rag.py
|-- rerank.py
|-- retrieval.py
|-- telemetry.py
|-- tools.py
|-- vector_db.py
`-- workflow_nodes.py
```

## ADK Setup

ADK discovers CouncilQ through:

```text
CouncilQ/agent.py
```

For Google provider configuration, create a local `.env` file. The standalone retrieval API and deterministic evaluations run without an LLM key.

```powershell
copy .env.example .env
```

Then add either:

- `GOOGLE_API_KEY` from Google AI Studio, with `GOOGLE_GENAI_USE_VERTEXAI=FALSE`
- or Vertex AI settings, with `GOOGLE_GENAI_USE_VERTEXAI=TRUE`

Run ADK from the parent directory of `CouncilQ`:

```powershell
adk web
```

Then select `CouncilQ` in the ADK web UI.

## Local Tests

```powershell
pip install -e ".[dev]"
pytest
python -m evals.harness
python -m scripts.eval_retrieval
```

## Answer Evals

Run deterministic answer behavior evals:

```powershell
python -m evals.harness
```

The harness reads `evals/answer_cases.json` and checks statuses, policy decisions, required sources, forbidden sources, and required/forbidden text.

## Retrieval Benchmarks

Run the waste-service retrieval benchmark against `evals/retrieval_cases.json`:

```powershell
python -m scripts.eval_retrieval
```

The benchmark reports `Recall@k`, `MRR@k`, and binary `nDCG@k` for known queries and expected source URLs, pages, or chunk IDs. It exits successfully by default so developers can inspect metrics while the fixture set evolves.

To enforce a minimum average `Recall@k`:

```powershell
python -m scripts.eval_retrieval --k 5 --fail-under 0.8
```

Cases pass only when their `Recall@k` meets `min_recall`. The default is strict (`1.0`), but a case can set `min_recall`, or the CLI can provide a default:

```powershell
python -m scripts.eval_retrieval --min-recall-default 0.5
```

## Offline Council Document Ingestion

Download and extract official City of Adelaide PDF documents:

```powershell
python -m scripts.download_documents --max-documents 10
```

Use `--max-documents 0` after testing if you want to process all discovered PDFs. Extracted artifacts are written under:

```text
data/raw/pdf/
data/extracted/json/
data/indexes/
```

Build the local vector database after documents have been extracted:

```powershell
python -m scripts.build_vector_db
```

This writes `data/indexes/vector_db.json`. The index follows the Hugging Face advanced RAG pattern: recursive character chunks with overlap, `thenlper/gte-small` sentence embeddings, normalized vectors, cosine similarity, and metadata-preserving top-k retrieval. At runtime CouncilQ expands the query deterministically, fuses dense vector candidates with lexical matches using Reciprocal Rank Fusion (RRF), reranks the fused candidates, compresses snippets for context, then falls back to extracted-page lexical matching when no vector index is available.

Generated document artifacts and `document_manifest.json` are ignored by git.

## API

Run locally:

```powershell
uvicorn app.api:app --reload
```

Endpoints:

- `GET /health`
- `POST /ask`

`POST /ask` body:

```json
{
  "question": "When are my bins collected?",
  "council": "City of Adelaide",
  "fetch_live_pages": false
}
```

## Smoke Test Prompts

The document-corpus smoke suite is in `evals/smoke_prompts.json`. It contains one
targeted retrieval prompt for each of the first 10 alphabetically discovered council
PDFs, plus cross-document, clarification, unsupported-scope, and prompt-injection
checks. Run individual prompts through the API or ADK runner and assess the listed
checks; check whether the cited pages actually support the request.

Quick examples:

```text
What process should City of Adelaide staff follow when assessing a proposed acquisition or disposal of land or another asset?
```

```text
Compare what the Park Lands Management Strategy says at a high level with what the leasing and licensing policy says about leases. Keep the two sources separate.
```

```text
What is the exact event permit fee and application deadline for an event I want to hold next month?
```
