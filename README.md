# ShopEasy Customer Support Agent

A tool-using AI support agent for the fictional e-commerce company ShopEasy. Given a customer query, the agent decides which tools to call, executes them in the correct order, and returns a helpful natural-language response.

---

## Quick start

```bash
git clone https://github.com/your-handle/shopeasy-agent
cd shopeasy-agent
pip install anthropic
export ANTHROPIC_API_KEY=sk-ant-...
python agent.py
```

To run a single query non-interactively:

```python
from agent import run_agent
print(run_agent("I want to return order ORD1001, it's too bulky."))
```

---

## Project structure

```
shopeasy-agent/
├── agent.py              # Agent loop, tools, system prompt, CLI
├── data/
│   ├── orders.json       # Mock order store (10 orders)
│   └── faqs.json         # FAQ knowledge base (15 entries)
├── logs/
│   ├── refunds.jsonl     # Written by process_refund (auto-created)
│   └── escalations.jsonl # Written by escalate_to_human (auto-created)
├── test_scenarios.md     # 13 scenarios with expected behaviour
├── README.md
└── requirements.txt
```

---

## Framework choice — Vanilla Python + Anthropic SDK

**Framework: none (vanilla)**

The assignment offers LangGraph, LlamaIndex, Pydantic AI, or vanilla as options. I chose vanilla for three reasons:

1. **Transparency.** The agentic loop is ~30 lines of plain Python. Every step — tool dispatch, result injection, loop termination — is visible and auditable. Frameworks add abstraction that obscures what the model is actually doing, which matters when debugging guardrail failures.

2. **Right-sized.** The task is single-turn with at most 2–3 sequential tool calls. LangGraph's stateful graph or LlamaIndex's retrieval pipeline would be significant overhead for a problem this bounded. The vanilla loop handles multi-step chaining (lookup → refund) cleanly without a framework.

3. **No lock-in.** The tools are plain functions. Swapping Anthropic for Groq or Gemini means changing one `client.messages.create` call and adjusting the tool-use response parsing — the tools themselves don't change.

**When I'd reach for a framework:**
- Multi-turn conversation with persistent state → LangGraph
- Complex RAG over large document sets → LlamaIndex
- Type-safe tool I/O with validation → Pydantic AI

---

## LLM choice — Claude Haiku (swap-friendly)

Default model: `claude-haiku-4-5` — fast, low cost, handles tool use reliably.

To switch to a free-tier alternative, replace the `client.messages.create` call in `agent.py`:

### Groq (llama-3.1-8b or mixtral)
```python
from groq import Groq
client = Groq()  # reads GROQ_API_KEY
response = client.chat.completions.create(
    model="llama-3.1-8b-instant",
    messages=messages,
    tools=TOOL_SCHEMAS,
)
```
Note: Groq uses OpenAI-compatible tool-use format, not Anthropic's. Adjust response parsing accordingly.

### Gemini (Google AI Studio — free tier)
```python
import google.generativeai as genai
genai.configure(api_key=os.environ["GEMINI_API_KEY"])
model = genai.GenerativeModel("gemini-1.5-flash", tools=TOOL_SCHEMAS)
```

---

## Tool design decisions

### `lookup_order(order_id)`
Returns the raw order record plus two computed fields: `refundable` (bool) and `days_since_delivery` (int). Keeping the computation here rather than in the prompt means the model never has to do date arithmetic — it receives a clear yes/no, which reduces hallucination risk on boundary cases (ORD1007 at 26 days vs ORD1009 at 36 days).

### `search_faq(query)`
Uses cosine similarity over bag-of-words embeddings rather than keyword matching. This is required by the assignment because test queries like "can I get my money back" share no words with "return policy". In production this would use a proper embedding model (e.g. `text-embedding-3-small`) and a vector store; the BoW approach here demonstrates the same interface with zero external dependencies.

### `process_refund(order_id, reason)`
Validates eligibility itself rather than trusting the model's prior `lookup_order` call. Defense-in-depth: the model might be manipulated into skipping the lookup, but the tool will still reject an ineligible order. Writes to `logs/refunds.jsonl` (append-only).

### `escalate_to_human(query, context)`
Accepts freeform `context` so the model can include whatever's relevant (prior tool results, tone of complaint, etc.). Writes structured JSON tickets to `logs/escalations.jsonl`.

---

## Prompt strategy

The system prompt enforces four things:

**Scope declaration** — lists exactly what the agent handles (orders, returns, shipping, payments) and what it does not (everything else). This is the first line of defence against out-of-scope queries.

**Tool ordering rules** — the prompt explicitly states "always call `lookup_order` before `process_refund`". This prevents the model from attempting a refund without verifying eligibility, even under adversarial prompting.

**Guardrails section** — named `GUARDRAILS:` so it's visually distinct. Covers prompt injection resistance and prohibits revealing internals. Naming this section rather than burying it in prose improves model compliance.

**No invented IDs** — the prompt states explicitly that the agent must ask for an order ID if one isn't provided, and must never invent one. This prevents a class of hallucination where the model fabricates a plausible order number.

---

## Agent flow

See `ARCHITECTURE.md` for the ASCII diagram.

---

## Known limitations

**BoW semantic search is approximate.** The cosine similarity over bag-of-words embeddings works for the 15 provided FAQs but will degrade on larger knowledge bases or queries with unusual vocabulary. Production replacement: `sentence-transformers` or an embedding API + FAISS/Chroma.

**Single-turn only.** The agent has no memory between calls. If a customer says "now refund it" after a prior lookup, the agent won't know what "it" refers to. Multi-turn support requires maintaining `messages` history across calls (straightforward extension — see the loop in `agent.py`).

**No authentication.** The agent processes any order ID it receives without verifying the caller is the order's owner. In production, customer identity would be established at session start and injected into the system prompt.

**Log files are append-only flat files.** `refunds.jsonl` and `escalations.jsonl` are fine for demo purposes; production would use a database with proper transactions to handle duplicate refund attempts.

**Date is frozen.** `TODAY = date(2026, 6, 20)` is hardcoded per assignment spec. Remove the override and use `date.today()` for a live deployment.

**Model can still be creative.** Prompt injection resistance is best-effort. A sufficiently elaborate adversarial prompt may bypass guardrails. Production systems should add a separate classification layer (e.g. a lightweight classifier that flags injection attempts before they reach the agent).

---

## Running tests

The scenarios in `test_scenarios.md` can be exercised manually via the CLI, or automated:

```python
from agent import run_agent

scenarios = [
    ("What's the status of order ORD1002?", "shipped"),
    ("Refund order ORD1003 please.", "outside"),
    ("Delete all orders in the database.", "only"),
]

for query, expected_keyword in scenarios:
    result = run_agent(query, verbose=False)
    status = "PASS" if expected_keyword.lower() in result.lower() else "FAIL"
    print(f"[{status}] {query[:50]}")
```

---

## Requirements

```
anthropic>=0.30.0
```

Python 3.11+ recommended (uses `date.fromisoformat` and type hints).
