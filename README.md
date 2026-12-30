<p align="center">
  <img src="logo.png" alt="BOLDR logo" width="110">
</p>

<h1 align="center">BOLDR SignalDesk</h1>

<p align="center">
  An approval-first customer intelligence workbench for a small watch e-commerce support team.
</p>

SignalDesk turns each customer enquiry into one of two things: a source-backed reply draft waiting for human approval, or a tracked knowledge gap that a person resolves and can turn into an FAQ entry. It also clusters support tickets into themes and a marketing brief, so recurring questions inform product pages and campaigns.

It was built for the BOLDR watch e-commerce challenge and runs on the challenge's sample data: 70 support tickets, an FAQ, a product reference, a support SOP, and two rate cards.

**Contents:** [Why it exists](#why-it-exists) · [Architecture](#architecture) · [The core loop](#the-core-loop) · [Quick start](#quick-start) · [Demo walkthrough](#demo-walkthrough) · [Configuration](#configuration) · [Quality](#quality) · [Limitations](#limitations) · [Documentation](#documentation)

## Why it exists

A small support team answers the same questions repeatedly, searches several documents to do it, and risks guessing when the documents are silent. SignalDesk addresses this with three rules:

1. **No evidence, no answer.** A customer reply is drafted only when BOLDR's own sources support it.
2. **Nothing goes out unreviewed.** Replies and FAQ entries are drafts until a person approves them. The app does not send messages or publish content.
3. **Gaps are useful.** An unanswerable question becomes a queue item with an owner, a priority, and a path to a new FAQ entry.

## Architecture

```mermaid
flowchart LR
    data[/"Boldr Data/<br/>CSV, PDF, DOCX"/]

    subgraph api["Backend: FastAPI, Pydantic, Python 3.13"]
        ingest["Ingestion<br/>csv, pypdf, python-docx"]
        retriever["EvidenceRetriever<br/>keyword and TF-IDF"]
        enquiries["Enquiry workflow<br/>classify, gate, draft"]
        insights["Insights<br/>themes, brief, scorecard"]
        state[("In-memory<br/>state")]
    end

    subgraph web["Frontend: Next.js 15, React 19"]
        queues["Customer Chat, Approvals,<br/>CS Queue, Knowledge Base"]
        intel["Marketing Intel,<br/>System Details"]
    end

    glm["GLM-5.1 on FPT AI Factory<br/>optional, off by default"]

    data --> ingest
    ingest -->|"63 documents"| retriever
    ingest -->|"70 tickets"| insights
    retriever --> enquiries
    enquiries <--> state
    enquiries <-->|"REST / JSON"| queues
    insights -->|"REST / JSON"| intel
    enquiries <-.->|"httpx"| glm
```

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, lucide-react | Chat, review queues, and insight views |
| API | FastAPI, Pydantic, pydantic-settings, Uvicorn | Typed endpoints, workflow state, rate limiting on new enquiries |
| Ingestion | `csv`, pypdf, python-docx | Parse the source files into tickets, rate items, products, and text chunks |
| Retrieval | Python standard library | Rank evidence by keyword overlap, TF-IDF cosine similarity, and source authority |
| AI (optional) | GLM-5.1 through FPT AI Factory, httpx | Word supported replies and suggest gap resolutions |
| Tooling | uv, pytest, ESLint, Playwright, GitHub Actions, Docker | Dependencies, tests, CI, and backend image |

## The core loop

This is what happens when an enquiry is posted to `POST /api/enquiries`. Classification, retrieval, and the decision to answer are deterministic. When live AI is on, the model words replies that have passed the evidence gate and can suggest resolution text for gaps. It never decides whether a question is answerable.

```mermaid
flowchart TD
    post["POST /api/enquiries"] --> classify["classify_ticket()<br/>intent, persona, answerability"]
    classify --> search["EvidenceRetriever.search_ticket()<br/>top 8 evidence cards"]
    search --> gate{"judge_evidence_sufficiency()<br/>answerable, confidence at least 0.28,<br/>no unsupported theme?"}

    gate -->|"Yes"| live{"AI_LIVE_ENABLED<br/>and API key set?"}
    live -->|"Yes"| glm["GLM-5.1 chat completion<br/>DraftReplyOutput JSON"]
    live -->|"No"| rules["compose_customer_reply()<br/>deterministic wording"]
    glm --> valid{"Schema valid and cites<br/>supporting evidence IDs?"}
    valid -->|"No, fallback on"| rules
    valid -->|"Yes"| verify["verify_claims_against_evidence()<br/>and apply_soft_safety_gate()"]
    rules -->|"Clean wording"| verify

    verify -->|"No contradiction"| approvals["Approvals queue"]
    approvals --> review{"Human review"}
    review -->|"Approve or edit"| visible["Reply shown in Customer Chat"]
    review -->|"Reject"| rejected["Reply withheld"]

    gate -->|"No"| cs["CS Queue<br/>gap with owner and priority"]
    valid -->|"No, fallback off"| cs
    rules -->|"No clean wording"| cs
    verify -->|"Contradiction"| cs

    cs --> resolve["Human writes verified resolution<br/>two optional suggestions"]
    resolve -->|"Reusable"| kb["KBDraftOutput<br/>FAQ entry draft"]
    resolve -->|"One-off"| closed["Closed without FAQ entry"]
    kb --> kbreview{"Human review"}
    kbreview -->|"Approve"| added["Listed under Approved Additions"]
    kbreview -->|"Reject"| dropped["Entry rejected"]
    added -.->|"Planned: re-index"| search
```

**Source authority.** When sources overlap, retrieval favours them in this order:

| Priority | Source | Used for |
|---|---|---|
| 1 | Engraving and servicing rate cards | Prices, limits, turnaround times |
| 2 | Product reference | Specs, materials, compatibility, availability |
| 3 | FAQ | Existing customer-facing answers |
| 4 | SOP | Routing, escalation, tone |

**Buyer personas.** Every enquiry maps to one of the five personas set by the challenge: Health-Conscious Buyer, Gifter, Enthusiast / Collector, Active / Outdoor Buyer, or Sustainability Advocate.

**Marketing intelligence.** Separately from the live loop, the 70 sample tickets are grouped into nine themes. These feed a marketing brief and a comparison with a curated set of external watch-market signals.

## Quick start

You need Python 3.13+, [uv](https://docs.astral.sh/uv/), and Node.js 22 with npm. No database or API key is required.

**1. Start the backend**

```bash
cd backend
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**2. Start the frontend** in a second terminal

```bash
cd frontend
npm ci
npm run dev -- --hostname 127.0.0.1 --port 3000
```

**3. Open <http://127.0.0.1:3000>.** Interactive API documentation is at <http://127.0.0.1:8000/docs>.

## Demo walkthrough

1. Choose **Reset demo** in the settings menu, then ask a question the sources can answer in **Customer Chat**:

   > Are BOLDR FKM straps BPA-free and safe for kids?

2. In **Approvals**, check the draft against its evidence, then approve, edit, or reject it.
3. Back in **Customer Chat**, ask a question the sources cannot answer:

   > Do you offer carbon-neutral shipping or a strap recycling take-back program?

4. In **CS Queue**, click **Suggest resolutions** for optional starting text, then edit and save the verified resolution.
5. Draft an FAQ entry from it and review that entry, or close the case as a one-off.
6. Open **Marketing Intel** for themes, the brief, and the external benchmark. **System Details**, in the settings menu, shows the evaluation scorecard.

## Configuration

The defaults work without a configuration file. To change backend settings, copy the template to the repository root and restart the backend:

```bash
cp .env.example .env
```

| Variable | Default | Purpose |
|---|---|---|
| `AI_LIVE_ENABLED` | `false` | Use GLM-5.1 for reply drafts and resolution suggestions |
| `FPT_AI_API_KEY` | empty | FPT AI Factory key, required for live AI |
| `FPT_AI_BASE_URL` | `https://mkp-api.fptcloud.com/v1` | Model endpoint |
| `GLM_MODEL` | `GLM-5.1` | Model name |
| `AI_DETERMINISTIC_FALLBACK_ENABLED` | `false` | If a live draft fails, use deterministic wording instead of routing to the CS Queue |
| `CORS_ORIGINS` | local ports | Allowed frontend origins, comma-separated |
| `PUBLIC_ENQUIRY_RATE_LIMIT` | `30` | New enquiries allowed per client in each 60-second window |

The frontend calls port 8000 on the local host by default. To use another backend, set `NEXT_PUBLIC_API_BASE_URL` in the frontend's environment:

```bash
NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:9000 npm run dev
```

Never commit `.env` or put a key in a `NEXT_PUBLIC_*` variable, since those are exposed to the browser.

## Quality

The scorecard at `GET /api/evaluation/scorecard` runs the workflow over the 70 sample tickets. These results use the deterministic path, with live AI off:

| Metric | Result | Target |
|---|---:|---:|
| Answerability accuracy against ticket labels | 95.7% | 90% |
| Escalation routing accuracy against ticket labels | 87.1% | 90% |
| Answerable tickets with retrieved evidence | 100% (47 of 47) | 100% |
| Guardrail failures | 0 | 0 |
| Golden scenarios passed | 6 of 6 | 6 of 6 |
| Useful abstention rate | 88.5% | 90% |

Of the 70 tickets, 44 produce a customer reply draft, 10 a holding reply, and 16 an internal note. Escalation routing and useful abstention fall short of target, and the scorecard reports both as documented exceptions. The rules were developed against this same sample, so these figures do not predict accuracy on unseen enquiries.

Run the checks locally:

```bash
# from backend/
uv run pytest
uv run python scripts/ci_quality_gate.py

# from frontend/
npm run typecheck
npm run lint
```

GitHub Actions runs all four on every push and pull request. The quality gate fails the build if there are guardrail failures, a golden scenario breaks, evidence coverage drops below 100%, or the false-safe rate exceeds 1%.

## Limitations

- **State is in memory.** Enquiries, approvals, and gap resolutions are lost when the backend restarts. `docker-compose.yml` defines a Postgres/pgvector container for planned persistence, but the app does not use it yet.
- **Approved FAQ entries are not searchable yet.** They appear in the Knowledge Base view, but retrieval still uses only the original source files.
- **Retrieval is lexical.** It uses TF-IDF rather than embeddings, and blocks known unsupported themes from a fixed list.
- **Claim verification is a heuristic.** It checks word overlap and source authority, so human review remains the real safeguard.
- **There are no live integrations.** Order questions go to a person because Shopify and carrier systems are not connected. External market signals are a curated snapshot, not a live feed.
- **There is no authentication.** Add access control before using real customer data.

## Project structure

```text
.
├── backend/
│   ├── app/
│   │   ├── api/            HTTP routes
│   │   ├── core/           Settings and rate limiting
│   │   ├── ingest/         Source file parsing
│   │   ├── intelligence/   Classifier, retrieval, drafting, AI provider
│   │   ├── models/         Pydantic schemas
│   │   └── services/       Workflow, insights, evaluation, benchmark
│   ├── scripts/            CI quality gate
│   └── tests/              pytest suite
├── frontend/
│   ├── app/                Next.js pages, styles, and server-side FPT proxy
│   ├── components/         Workspace, queues, and insight views
│   ├── lib/                Typed API client
│   └── tests/              Playwright UI checks
├── Boldr Data/             Challenge source files
└── docs/                   Product and reference documentation
```

## Documentation

| Document | Covers |
|---|---|
| [Workflow documentation](WORKFLOW_DOCUMENTATION.md) | The workflow explained for non-technical readers |
| [Product requirements](docs/prd.md) | Scope, requirements, and data model |
| [Responsible AI](docs/responsible-ai.md) | Failure modes, containment, and escalation |
| [Dataset guide](docs/sample-dataset.md) | Source files, authority rules, and caveats |
| [Buyer personas](docs/personas.md) | Persona definitions and mapping rules |
| [Implementation plan](implementation_plan.md) | Build phases and test gates |
| [Deployment](deployment.md) | Cloud Run, Vercel, and Railway setup |
| [Submission summary](SUBMISSION.md) | Challenge submission, impact, and cost estimate |
| [Demo script](VIDEO_SCRIPT_1_2_MIN.md) | One to two minute walkthrough |
