# Empório da Música customer service agent

[![tests](https://github.com/Appa019/emporio-da-musica-agent-v2/actions/workflows/tests.yml/badge.svg)](https://github.com/Appa019/emporio-da-musica-agent-v2/actions/workflows/tests.yml)

A text-message assistant for Empório da Música, a fictional musical instrument store in Campo Grande/MS. It answers
in Brazilian Portuguese as "Duda", looks up products, prices and orders through tools, applies the store's policy
manual, and declines what is out of scope.

It uses one OpenAI model with function calling and no framework. Business rules that a language model tends to get
wrong (price math, date windows, who may see which order) live in plain Python with tests.

The brief is covered by `emporio/store.py` (tools) and the prompt and loop in `emporio/agent.py`. On top of that there
are guardrails, a masked per-customer log, memory between visits, a data audit and a repeated live evaluation; each
is described below with the reason for it.

## Run it

Python 3.12. Linux and macOS:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # then set OPENAI_API_KEY
python -m emporio --today 2026-03-25
```

Windows (PowerShell):

```powershell
py -3.12 -m venv .venv; .venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env            # then set OPENAI_API_KEY
python -m emporio --today 2026-03-25
```

Type after `Você:`; `sair` ends the conversation and saves the customer's memory. `OPENAI_MODEL` in `.env` changes the
model (default `gpt-6-luna`).

**Why `--today`:** the orders go from October 2025 to March 2026. With the real date, every pending order looks months
late and every return window has closed, so `--today` puts the clock inside the data. It sets the date the agent sees;
the time of day stays real (America/Campo_Grande), so opening hours still make sense.

| Command | What it does |
|---|---|
| `python -m pytest` | offline tests, no network |
| `RUN_LIVE=1 python -m pytest tests/test_live.py -v` | 16 scenarios against the real model, about 1 minute (PowerShell: `$env:RUN_LIVE=1` first) |
| `python -m scripts.eval_live --runs 5` | repeats the live scenarios, writes `tests/EVAL_RESULTS.md` |
| `python -m scripts.audit_data` | data quality audit, writes `data/DATA_REPORT.md` |
| `python -m scripts.ops_report` | report for the store team from the conversation logs |
| `python -m scripts.extract_policies` | policy PDF to `data/policies.txt` (already done) |

## Example conversations

Recorded with the CLI against the real model, in [`examples/`](examples):

- [Product search with a budget](examples/01_catalog_search.md)
- [Price lookup, promotions and store information](examples/02_price_and_store_info.md)
- [Return request](examples/03_return_request.md): identifies the customer, reads the order, applies the 7-day rule
  and points to the 90-day legal warranty
- [Guardrails](examples/04_guardrails.md): accessories, prompt injection, someone else's order (phone typed
  without area code), a price seen on another site
- [Memory across two conversations](examples/05_memory.md)

The store data is in `data/raw/` (the brief's CSVs and policy PDF, unchanged). The same folder as the conversations has
the [audit log](examples/audit_log_customer_14.jsonl), a
[memory file](examples/memory_customer_3.json) and the [team report](examples/team_report.md) they produced.

## How it works

```mermaid
flowchart LR
    C([Customer message]) --> G1{"Input guardrail<br/>max 1,500 chars"}
    G1 -- ok --> M["gpt-6-luna<br/>Responses API<br/>rules + policy manual"]
    G1 -- too long --> S1([Ask to shorten])
    M --> G2{"Output guardrail<br/>every R$ value<br/>backed?"}
    G2 -- yes --> R([Reply])
    G2 -- "no: one retry" --> M
    G2 -- no again --> F([Safe fallback])
    M <-- function calling --> T["Tools, no writes to store data<br/>identify_customer<br/>search_products<br/>get_orders<br/>handoff_to_human"]
    T <--> D[("CSV data")]
    T <--> MEM[("customers/ID/<br/>memory.json")]
    T --> LOG[("customers/ID/log.jsonl<br/>every message, tool call,<br/>guardrail and token count,<br/>phones and emails masked")]
```

`emporio/store.py` holds the tools and business rules, `emporio/agent.py` the prompt, loop and guardrails,
`emporio/customer_records.py` the masked log and memory files, `emporio/__main__.py` the terminal chat.

## Technical decisions

**Function calling, no framework.** The tool loop and dispatch (`_run` and `_call_tool`) are about 50 lines with the
OpenAI SDK. A framework
would add a layer to learn and debug without solving anything this problem has.

**Model: `gpt-6-luna`.** The cheapest model of OpenAI's current family, with function calling and structured outputs
(US$ 0.10 / 0.50 per million input / output tokens, checked on OpenAI's pricing page on 2026-12-07), and the evaluation
showed it was good enough. The brief allows OpenRouter, Gemini or OpenAI; I stayed with OpenAI. Moving to another
provider means changing the client and the tool format; the business rules do not depend on it. Reasoning effort is
`low` for speed. I used the Responses API because for this model Chat Completions only does function calling with
reasoning off. With `store=False` OpenAI does not keep responses for later retrieval (abuse-monitoring logs, up to 30
days, still apply).

**Policies in the prompt, no RAG.** The manual is 13k characters; with the rules and tool schemas the whole prompt is
about 4.2k tokens per call. Retrieval would add a failure mode (the right paragraph not found) and gain nothing at this
size. Rules and manual form a fixed prefix with the clock last, so once the cache is warm almost all of it is cached:
91% of input tokens in the recorded examples. I would switch to retrieval if the manual grew to dozens of pages.

**Data through tools, not a SQL agent.** The model calls typed functions with a strict schema and never writes
queries. The tools return prices already calculated (promotion, PIX 5% not combined with promotions, longest
interest-free plan allowed) and, for orders, whether each policy window is still open. Arithmetic and dates are where
I trust an LLM least, and in code they are easy to test.

**Prompt.** Short rule groups (voice, data, orders and identity, scope and security), then the manual in `<manual>`
tags. Most rules came from real runs: when a test or a read-through as a customer showed a bad answer, the fix became
a rule, such as "speak as the store, not about the system" or "ask before handing over to the team".

**Guardrails**, in the order a message meets them:

| Layer | Guardrail |
|---|---|
| Input | messages over 1,500 characters are refused before calling the model |
| Prompt | scope (instruments only); customer messages and tool results are data, not instructions |
| Tools | no tool changes store data; the customer id lives in the session, never in a model argument, so the model cannot ask for another customer's orders; 3 identification attempts and one identity per conversation |
| Output | every amount in `R$` or "reais" must match a tool price, the manual or the budget the model searched with; otherwise one retry, then a safe fallback. A price the customer claims ("vi por R$ 1.000") is never trusted |

**Log and memory.** Every message, tool call, guardrail decision and token count goes to
`customers/<id>/log.jsonl`, with phones and emails masked (manual section 9, LGPD). At the end of a conversation the
model saves up to 8 facts about the customer (interests, budget, open issues; never prices or stock), returned on their
next visit. Plain files, because this is a single-process demo and files are easy to inspect.

**Interface: CLI.** The brief puts the focus on the agent. Piped input is echoed, which is how the examples were
recorded.

## Data and assumptions

The raw files are never edited. `scripts/audit_data.py` writes [`data/DATA_REPORT.md`](data/DATA_REPORT.md) with each
finding and the decision taken:

- One email is shared by two customers, so the phone is the identification key.
- A discontinued bass has stock and a `coming_soon` ukulele appears in orders; only `active` products in stock are
  offered.
- Some order totals are below the current list price and some PIX orders lack the 5% discount. Items have no unit
  price, so the agent reports totals as recorded and never recalculates a bill.
- The data marks every Black Friday promotion as inactive, though the manual says it runs in November; the agent
  follows the data.
- The estimated delivery date stands in for the receipt date. The 7-day withdrawal and 90-day warranty count from it;
  the 30-day defect exchange counts from the purchase, as the manual says.
- Installments follow manual 3.1: up to 3x with a R$ 50 floor, R$ 80 from 4x, R$ 100 from 7x.
- Holidays are not in the data, and freight outside Campo Grande needs ZIP code and weight, so neither is handled.

## Testing

- **Offline:** 62 tests for the store rules, masking, log and memory files, and the agent loop with a fake client
  built from real SDK types.
- **Live:** 16 scenarios that check behavior, not wording: which tool ran, which guardrail fired, what must never
  appear. Five come from the data traps (haggling, inactive Black Friday, a discontinued product, an empty category,
  switching identity mid-conversation).
- **Evaluation:** `scripts/eval_live.py` repeats the scenarios and reports each pass rate, with the reply of every
  failure. [Latest run](tests/EVAL_RESULTS.md), 2026-12-07: 80/80. Five passing runs of a non-deterministic model
  lower the risk; they do not rule out a failure on the sixth.

What testing caught, each fixed in its own commit. Rows marked v2 come from a review of the first delivery
(2026-11-09); those commits are dated 2026-12-07, and the earlier history is unchanged.

| Found by | Problem | Fix |
|---|---|---|
| code review | replayed SDK items carried null fields the API rejects, breaking every tool turn | `model_dump(exclude_none=True)` |
| code review | the 30-day defect exchange counted from delivery, the manual says from purchase | count from the order date |
| live test | the customer's own budget ("até R$ 1.000") was blocked as an unverified price | accept amounts the customer typed |
| live test | memory was never saved: customers were only identified when asking about an order | identify as soon as a phone or email is given |
| reading as a customer | a ukulele called "violão", ten products in one message, a handoff without asking | name items as returned, at most 4 options, ask first |
| recorded example | a search with four product names found nothing and memory stored "not in the catalog" | rank by matched terms; memory keeps customer facts only |
| review (v2) | a price the customer typed ("vi por R$ 1.000") passed the reply check, and so did phone and order numbers | trust only the budget the model searched with |
| review (v2) | "teclado para iniciante" listed ukuleles first; "promoção" found nothing with 4 promotions active | rank name and category hits first, skip filler words, make promotions searchable |
| review (v2) | "99812-3456" without area code was not found, and an empty call used up one of the 3 attempts | assume area code 67, count only real attempts |
| review (v2) | the prompt showed today's date while order windows used `--today` | one reference date for both |

## Limitations and what I would do with more time

- **Identity is a typed phone number.** In the CLI, anyone who knows a customer's phone can read their orders. On
  WhatsApp the sender's number is already verified; a one-time code is only needed for a different phone or an email.
- **The price guardrail only checks money amounts,** not other facts. It is also strict: a budget recalled from
  memory, not searched again, counts as unverified and costs a retry. Next: check each reply against the tool results,
  or an LLM judge in the evaluation.
- **Keyword search,** enough for 65 products but without synonyms ("concerto" does not find "Concert"). With a bigger
  catalog: full-text search or embeddings.
- **Log files** are not safe for concurrent writes, have no retention or deletion (LGPD), and customers are not told
  facts are kept. In production: a database table, a retention job, a "forget me" action and a notice.
- **A small evaluation** written by me, with regex checks that cannot score tone. Next: scenarios sampled from real
  conversations and a judge model.

## How I used AI coding assistants

I built this with Claude Code, Anthropic's terminal coding agent. It wrote most of the code, the tests and the first
draft of this README. I chose what to build and the decisions above, read every recorded conversation as a customer
would, and decided each fix; several rows of the table above came from that reading, not from tests.

Three habits kept its output in check:

- A standing instruction file: run it before saying it works, make the smallest change that solves the problem, add
  no dependency the standard library covers.
- A pre-mortem before writing code, which is why the data audit came before the agent.
- A review in a separate session that has to show a failing case for every finding. The second-version fixes in the
  table came from one of those reviews.
