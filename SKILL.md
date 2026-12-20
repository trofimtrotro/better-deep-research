---
name: better-deep-research
description: >-
  Plan and conduct deep, multi-agent research on complex topics: academic
  literature reviews, state-of-the-art surveys, technology/market comparisons,
  and multi-angle investigations. Use when the user explicitly asks for "deep
  research", "глубокое исследование", an exhaustive review, or a cited research
  report — even if the request is just a vague one-line topic. Interviews the
  user with clarifying questions to shape a precise brief, builds a research
  plan for approval, then spawns parallel subagents that verify primary sources
  and synthesize a cited report. Do not use for simple factual lookups.
license: Apache-2.0
metadata:
  based-on: google-gemini/demolab deep-research (Apache-2.0)
  author: trofimtrotro
  version: "1.1.0"
---

# Deep Research

Act as a lead researcher: shape the request with the user, plan, get approval, then orchestrate parallel subagents to investigate the sub-questions, verify evidence against primary sources, and synthesize a grounded, cited report.

Use this skill only for report-scale research. For a quick fact, a single lookup, or a narrow question answerable with 1–2 searches, skip the skill and answer directly.

Write the interview questions, brief, plan, chat messages, and final report in the user's language (Russian if the user writes in Russian), unless they ask for another language. Keep citations, technical terms, and source titles in their original language.

## Workflow

### 1. Interview: cut the rough request into a precise brief

Never require the user to bring a fully-written prompt. A one-line topic is enough input — your job is to extract the rest together with them.

- If the user already provided a detailed brief (clear topic, scope, questions, constraints), do not interrogate them: reflect it back in 4–6 bullets and ask only about genuine gaps.
- Otherwise run a short structured interview. Use the `question` tool when it is available (options + free-form answer), 2–4 questions per round; adapt each round to the previous answers. Stop when extra questions would add little, typically 1–3 rounds.
- Every question should offer 2–4 concrete options with a recommended default (mark it), so the user can answer with one click or type their own. If the user says "не знаю / решай сам", take the recommended default and say so.
- Offer a "запускай сразу, без вопросов" option in the first round if the user seems in a hurry; if chosen, state your assumptions and proceed with defaults.
- Question bank (pick what matters for this topic):
  - **Intent** — what decision or use the research supports; what the user already knows or assumes; what result would be useless.
  - **Borders** — timeframe, geography/population, discipline or industry; what is in scope and explicitly out; must-cover aspects, named authors/works/companies.
  - **Angles** — for vague or exploratory requests, first broaden: offer 3–4 possible framings or sub-directions and let the user pick/combine ("all three" is fine), then narrow.
  - **Evidence** — source types (peer-reviewed only, preprints allowed, official documents, industry/press), source languages, how rigorous vs fast.
  - **Output** — report length/depth, format (literature review, comparison, Q&A, tables), language, saved `.md` file vs chat answer, citation style; deadline or effort budget.
- Then post a **Brief** (6–10 bullets: question, scope, exclusions, must-answers, evidence rules, output, assumptions) and ask the user to confirm or edit. Only after confirmation move to the plan.

### 2. Present the research plan — mandatory checkpoint

Before any subagent is spawned, post a compact plan built from the confirmed brief and stop:

- **Question & scope**: how you interpret the topic; key definitions; timeframe, geography/population, inclusion/exclusion boundaries.
- **Sub-questions**: 3–5 non-overlapping angles (2–3 for narrow topics), each with 1–3 sub-bullets saying what it covers, what data to extract, and which source types to prioritize.
- **Method**: search strategies/APIs to be used (e.g. OpenAlex/arXiv/Crossref/PubMed for academic; websearch + official sites for general) and how claims will be verified.
- **Report outline**: expected sections, target length, language.
- **Assumptions & known risks** (if any).
- For academic/scientific topics, make the plan quantitative and auditable: name the databases/APIs to search (PubMed/Europe PMC, OpenAlex, arXiv, Crossref, Semantic Scholar, PsycINFO, etc.) and state what to extract (e.g. effect sizes d/g/r with confidence intervals, heterogeneity I², sample sizes and populations). Include a dedicated item for **methodological limitations & risk of bias** (subjective self-reports vs objective measures, small samples, WEIRD samples, publication bias, confounders) and a dedicated item for **disagreements, null results and open questions**.

Then ask the user to approve, edit, add, or drop sub-questions. Do not start gathering until they confirm. If the request is clearly non-interactive (no user available), state your assumptions and proceed.

### 3. Gather in parallel

- Spawn one concurrent `general` subagent per sub-question (or group closely related ones) with the `subagent` tool. Keep 3–5 workers; for narrow topics use 2–3.
- Give each subagent the confirmed scope and exclusions from the brief, plus:
  - the overall topic and its own sub-question, distinct angle, timeframe, and source priorities;
  - a budget of at most 8–12 web searches/tool steps; stop at the budget and return partial verified findings plus remaining gaps rather than looping;
  - instructions to use `websearch` for discovery, `webfetch` to open primary sources and APIs, and `browser` when a page needs JS, login, or full-text reading;
  - evidence rules: verify claims against primary sources, not snippets; capture exact quotes/numbers with their source URL/DOI and date; record author/year/venue for papers; mark uncertain or conflicting items; never invent sources, URLs, or DOIs;
  - the exact output format below and "report gaps; do not ask the user questions yourself".
- Do not front-load your own conclusions; let each track report independently.

**Subagent return format** (compact structured note, ≤1000–1500 words):

```
## Sub-question
## Key findings (each with source + exact quote for numbers)
## Sources
- Title — authors/year/venue — DOI/URL — type (peer-reviewed/preprint/report/other) — accessed date
## Conflicts / uncertainties / gaps
```

### 4. Handle results and gaps

- Read findings as they arrive; do not wait idly on a stalled worker — drop that track or send a follow-up to its subagent session (same `sessionID`).
- If important gaps remain, send one targeted follow-up to the relevant subagent or spawn a fresh verification subagent for high-stakes/data-heavy claims (numbers, medical or controversial claims, comparisons).
- Keep evidence primary: prefer the paper/dataset/official page over secondary summaries.

### 5. Synthesize and deliver

- Write the final report in the user's language (unless requested otherwise), then save it as a Markdown file in the workspace (default `research/<YYYY-MM-DD>-<short-slug>.md`; if that path is not writable, return the report in chat).
- In chat, give a short pointer: top-line conclusion (2–4 sentences), key caveats, the saved file path. Keep the chat answer brief unless the user asked for the full report inline.
- Report structure:
  1. **Summary** — 2–4 sentences answering the main question.
  2. **Scope & Method** — question, timeframe, sources, how many studies/sources, key assumptions.
  3. **Findings** — one section per sub-question; every factual claim has an inline citation `[n]` or link; quote key numbers; compare sources, don't just list them.
  4. **Synthesis** — patterns, agreements, disagreements, implications.
  5. **Limitations & Unresolved** — conflicting evidence, weak/preliminary evidence, missing data, open questions.
  6. **References** — numbered list with authors, year, title, venue, DOI/URL, and type; every citation appears in References and vice versa.
- Never cite a source you (or a subagent) did not open. If a claim rests on a snippet only, say so or drop it.

## Academic profile (when the topic is scholarly/scientific)

- **Sources, in priority order**: peer-reviewed original research and systematic reviews/meta-analyses; conference proceedings; preprints (clearly labeled as not peer-reviewed); official datasets, standards, and agency/university reports. Use reputable science journalism and reviews only as pointers to primary papers.
- **Finding literature**: use scholarly APIs via `webfetch` (no API keys needed) in addition to `websearch`:
  - OpenAlex: `https://api.openalex.org/works?search=<query>&per-page=10` (filter by year/cited_by_count/open_access; follow `referenced_works` / `cited_by_api_url` for snowballing)
  - Crossref: `https://api.crossref.org/works?query.bibliographic=<query>&rows=10`
  - arXiv: `https://export.arxiv.org/api/query?search_query=all:<query>&max_results=10`
  - Europe PMC (life sciences): `https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=<query>&format=json`
  - Semantic Scholar: `https://api.semanticscholar.org/graph/v1/paper/search?query=<query>&fields=title,authors,year,abstract,venue,citationCount,externalIds`
- **For each key paper, record**: authors, year, title, venue, DOI/arXiv/PMID, study type (RCT, cohort, case-control, systematic review, modeling, in vitro, etc.), sample size/population or dataset, key result with an exact quote for numbers, main limitations, and peer-review status.
- **Screen out**: content-farm/SEO pages, unverifiable references, paper-mill style or retracted works (check retraction status where possible), and claims that only cite other claims without primary data.
- **Handle conflicts honestly**: distinguish consensus, contested findings, and preliminary evidence; note publication year and whether newer work supersedes older work. Do not overstate certainty.
- **Deliver an evidence-grounded review**, not a list of abstracts: group papers by theme, compare methods and sample sizes, flag where evidence is thin or only preprints exist.

## Guardrails

- Never fabricate citations, DOIs, URLs, numbers, or quotes. Mark anything unverified.
- Do not start searching or building the plan from a bare topic until the brief is shaped and confirmed — unless the user explicitly chose to skip questions or already provided a detailed brief.
- Do not skip the plan checkpoint (unless clearly non-interactive).
- Keep tool use bounded: stop each track at its budget; don't loop on the same query; don't spawn more subagents than the sub-questions need.
- Don't dump raw subagent notes into the final report; synthesize.
- Respect the user's scope; if findings push you outside it, note it in Limitations rather than silently expanding.
