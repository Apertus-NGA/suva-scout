# PITCH_FACTS: hard facts for the 10-slide pitch

> Written Sat 28 Nov 2026 from the `reserve/full-pipeline` worktree (commit `ec55fe2`), its database
> (`localhost:54330`, triage run 26) and the committed `results/`. Every item has a status:
> **MEASURED** (with the command or file), **IMPLEMENTED** (with path), **PLANNED** (not built) or **UNKNOWN**.
> Anything marked *estimate* is a calculation from measured inputs, not a measurement.
> "v3 summariser" means the design pasted on 28 Nov (record of propositions, speaker check, entailment ≥ 0.9,
> one writing call per language, v2 fallback). **No v3 code exists in the repo: it is PLANNED and not measured.**

## Headline numbers

| | |
|---|---|
| **Recall** | **0.932 (55 of 59)** of Suva's known relevant rulings, tested on a quarter the model did not train on. Out of quarter, 2 folds pooled. MEASURED, `results/triage_pipeline.json` |
| **F2** | **0.772** at 120 submitted (precision 0.458). Same test |
| **Funnel, Q2/2026** | **2,096 rulings decided → 421 pass Gate 1 → 76 on the relevant list**. By publication date: 2,012 → 366 → 78. MEASURED, DB |
| **Summary quality** | Not validated. An open-weights judge (gpt-oss-120b) rated 13 of 42 summaries usable (31%: DE 14%, FR 48%), with an unvalidated rubric. MEASURED, `results/judge_run_pipeline_v1.json` |
| **Cost / month** | About 1.5 to 2.1 M input tokens and ≤ 25 k output tokens of Apertus 70B (*estimate*). No CHF price exists in the repo: CHF is UNKNOWN (formula in §7, Q26) |

**Five corrections before the slides go out**
1. Sources are **not** tried one after another. All three run on every refresh and are merged by trust tier (claim a).
2. Gate 2 does **not** use a JSON feature schema. It asks Apertus six one-token questions and reads the answer probabilities (claim c).
3. Summary sentences do **not** link to source passages (claim e).
4. Overrides and edits are saved, but **nothing retrains on them yet**: `make refit` is a stub. There is no LoRA (claim g).
5. **There is no submitted-list file.** "76" is `predictions.relevant` for decision-date Q2.

---

## 1. Data loading (slide 4)

**Q1. Sources and fallback.** PARTLY as described.
- **Pitch:** we read three public sources and keep the most trustworthy value for each field. If the court's own site blocks us, the other two still deliver.
- **Sources** (IMPLEMENTED, `src/suva_data/config.py:68-72`, `:91`, `:103`):
  - **Tier 1, the ground truth:** bger.ch daily "Neuheiten" lists, `https://www.bger.ch/ext/eurospider/live/de/php/aza/http/index_aza.php?date={YYYYMMDD}&lang=de&mode=news` (`src/suva_data/sources/bger_lists.py:36`).
  - **Tier 2:** the entscheidsuche.ch mirror, `https://entscheidsuche.ch/_search.php`.
  - **Tier 3:** the daily-updated Hugging Face dataset `voilaj/swiss-caselaw`, files `https://huggingface.co/datasets/voilaj/swiss-caselaw/resolve/main/artifacts/parquet/deltas/{day}.parquet` (`src/suva_data/sources/hf_daily.py:57-60`).
- **The order you listed is the reverse of the trust order.** The code ranks bger.ch > entscheidsuche > Hugging Face (`src/suva_data/ingest.py:11`).
- **How "fallback" really works:** `ingest()` runs **all three on every refresh**: bger.ch, then the HF daily files, then the mirror for rulings not yet held. The reconciler then picks each field's value by tier (`ingest.py:~160-260`).
  - bger.ch stops at the first firewall block (HTTP 403/429, or a page containing "Incapsula"), or after 3 consecutive errors (`bger_lists.py:346-394`).
  - Any source that fails is recorded as `failed`, and the run becomes `partial`; it does not abort.
- **Slide wording that is true:** "always try the court first; two independent sources cover it when it blocks; higher-trust sources win."

**Q2. Refresh trigger and duration.**
- **Trigger:** IMPLEMENTED.
  - A refresh button in the UI (`src/web/src/components/UpdateControl.tsx:49`) calls `POST /api/updates` (`src/suva_app/main.py:232`).
  - It runs a background ingest "since the last update" (with overlap) or over a chosen publication-date range, then re-scores (`src/suva_app/updates.py`).
  - CLI: `python -m suva_data ingest --since-last` or `--from … --to …`.
  - No cron or scheduler exists; the `make crawl` target is a stub.
- **Duration:**
  - **Incremental ingest:** MEASURED, 3.5 s for the one recorded incremental ingest (`ingest_runs` id 3, status `partial`, 28 Nov 08:20).
  - **Re-scoring from cached answers:** 12 s (`/usr/bin/time -p make triage`, REPLAY, run by me today).
  - **Full crawl from scratch:** UNKNOWN.
  - **Live refresh including new Apertus calls:** UNKNOWN.

**Q3. Quality checks per record.** IMPLEMENTED.

On ingest:
- **Duplicates:** unique on (docket, decision date) and on (source, source key); duplicate source keys are flagged (`db/migrations/001_init.sql:41,61`; `bger_lists.py:307-310`).
- **Docket format:** a CHECK constraint `^\d{1,2}[A-Z]_\d+/\d{4}$`.
- **Dates:** missing or invalid decision dates are logged, and a CHECK enforces publication date ≥ decision date.
- **Bad text:** error pages and texts under 600 characters are stored but never used (`src/suva_data/textnorm.py:9,40-47`).
- **Cross-source mismatches:** differing values or texts are written as conflicts, and the ruling gets `flags.text_mismatch` (`reconcile.py`).
- **Add-only:** a stored record is never rewritten (`load.py:373-403`). The whole run is one transaction.
- **Language:** a CHECK limits it to de/fr/it, taken from source metadata. **There is no language detection on the text.**

In the build report only: 15 named checks, all PASS (`src/suva_data/verify.py` → `data/quality_report.md`).

**Q4. Deep link.** IMPLEMENTED.
- `rulings.official_url` (`001_init.sql:37`) is filled for every ruling (`data/quality_report.md`).
- The UI shows it as "Open on bger.ch" (`RulingPage.tsx:128`).
- Format: `https://search.bger.ch/ext/eurospider/live/de/php/aza/http/index.php?lang=de&type=show_document&highlight_docid=aza://DD-MM-YYYY-8C_681-2025` (`docs/DATA.md:55`). The host varies between search.bger.ch and relevancy.bger.ch depending on the source.

## 2. Gate 1: rules (slide 5)

**Q5. The rules.** IMPLEMENTED, `src/courts.py` (sets at `:36-76`), matter names in `src/areas.py`, doc `docs/LAYER1.md`.
- **Pitch:** we keep every social-insurance and insurance-law ruling, plus any ruling whose text names Suva or accident insurance.
- **Kept by subject:** courts 8 and 9 (letters C, D, F, G) in accident, military, disability, health insurance or occupational pensions; court 4 (A, D, F, G) in contract law or civil liability.
- **Also kept by text,** whatever the court: the text names Suva, CNA or INSAI, an accident- or military-insurance term, or an insurance-contract / daily-allowance-insurance term.
- **When code cannot read the matter** (no rubric and an unclear subject line), Apertus 70B picks it from a list of 8 options in a single token. The ruling is dropped only if the kept matters get under 10% probability. A failed call keeps the ruling (`src/area_judge.py`).
- **So Gate 1 is not 100% deterministic:** about 140 of 6,055 rulings get the Apertus reading (`docs/LAYER1.md`). It runs at temperature 0, so it is repeatable in practice.

**Q6. Can a lawyer change the rules without code?** **No.**
- The rules are Python constants and regular expressions in `src/courts.py` and `src/areas.py`.
- There is no config file and no UI for them.

**Q7. N and M.** MEASURED, DB queries on `rulings` joined with current `predictions`, run 26.

| Q2/2026 defined by | N crawled | M pass Gate 1 | On the relevant list |
|---|---|---|---|
| Decision date (what the pipeline cuts on; Suva's list follows it) | 2,096 | 421 | 76 |
| Publication date 1 Apr – 30 Jun | 2,012 | 366 | 78 |
| Either date | 2,629 | 529 | 96 |

- 179 rulings in the database have no publication date (bger.ch lists missing), so the publication-date row is a lower bound.

**Q8. Gate 1 recall on Suva's labelled data.** MEASURED: **59 of 59 = 100%**.
- Query: Suva-list labels joined with Gate 1–kept rulings in the DB.
- The gate keeps 646 of 3,936 rulings decided in Q4/2025 and Q1/2026, i.e. it removes 84% of the volume.
- `python3 src/courts.py --recall` gives the same 59/59 per `docs/LAYER1.md` §5. It could not be rerun here: `data/cache/labels.parquet` is missing in this worktree.

## 3. Gate 2: classifier (slide 6)

**Q9. What Apertus extracts.** IMPLEMENTED, `src/triage/readings.py:16-23,76-83`, prompts in `src/triage/reading_prompts.py`.
- **Pitch:** Apertus answers six narrow questions about each core ruling. We read how sure it is, not the words it writes.
- **The six readings:**

| Reading | Plain English | Value |
|---|---|---|
| `verdict` | Would Suva's legal department include this ruling? (rubric with base rates) | P(Ja) |
| `yes_strict` | Does the court make its own reusable legal statement? | P(Ja) |
| `scale_generic` | How much does it teach beyond this case? (1 to 5) | expected level |
| `scale_area` | The same, worded for its area of law | expected level |
| `scale_headnote` | How substantial would a headnote be? (1 to 5) | expected level |
| `scale_tail` | The generic scale, on the later 65% of the reasoning | expected level |

- **Output format:** **no JSON schema.** Each reading returns one token, read from its log-probabilities. The six are standardised and averaged into one "consensus" input.
- **Settings:** `max_tokens=1`, `logprobs=True`, `top_logprobs=20`, `temperature=0` (hard-coded for every call, `src/llm/client.py:161`). Model `LLM_NAME` (70B).
- **Coverage:** only "core" rulings are read (accident, military or disability insurance, more than one judge): 133 of the 421 kept in Q2/2026. The other kept rulings get a neutral consensus.
- **The other 11 inputs are read by code, not Apertus** (`src/signals/structural.py`): area, single judge, five judges, appeal by an insurer or authority, Suva a party, another accident insurer a party, manifestly unfounded, publication mark, core accident topics in the text, long accident ruling.

**Q10. The classifier.** IMPLEMENTED, `src/triage/scorer.py`.
- **Model:** a sign-constrained logistic regression (scikit-learn): each rule may only push in the direction a lawyer expects, otherwise its weight is 0. L2, C = 1, balanced classes, standardised inputs.
- **Regularisation:** a sweep of L1 and L2 with C from 0.003 to 3 found C = 1 best or tied; XGBoost was worse (`results/triage_model_sweep.json`).
- **Training data:** all 646 Gate 1–kept rulings of Q4/2025 and Q1/2026 (59 relevant).
- **The cut is not a probability threshold.** It is a share: in each decision quarter, the top-scored rulings are listed, as many as **40%** of that quarter's core rulings (`scorer.py:66`).
  - The 40% was picked among 28–60% *after* seeing results, so it is optimistic (`docs/TRIAGE_PIPELINE.md` §1).
  - A score cut frozen at 0.4723 is used only for the Q3/2025 check.
- **Validation:** there is no random split. The model is fitted on one listed quarter and tested on the other, and the two results are pooled.

**Q11. Top weights** (per standard deviation, `results/triage_pipeline.json` `rule_weights`). MEASURED.
- Raises the score:
  - disability insurance +2.26
  - accident or military insurance +1.28
  - Suva is a party +1.07
  - another accident insurer is a party +0.57
  - appeal brought by an insurer or authority +0.36
- Lowers the score:
  - decided by a single judge −2.25
  - dismissed as manifestly unfounded −0.28
- Apertus consensus: +0.31.
- "Disability +" is relative to the other kept areas (health, pensions, contract), not to accident insurance.

**Q12. A real explanation card.** MEASURED: `relevance.explain(conn, 4951)`, the code the UI calls (`src/suva_app/workspace.py:152`).

> **8C_681/2025** (published 4 Jun 2026): score **99/100**, **suspected relevant**.
> For: Accident or military insurance **+3.59** (strong) · Suva is a party **+3.51** (strong) · Appeal by an insurer or authority **+1.25** (moderate). Also: Apertus readings +0.89, core accident topics in the text +0.75. Against: none.

- Effects are pushes on the log-odds.
- This ruling also already has DE and FR summaries in the DB.
- Want a "−" line? Pick a single-judge or manifestly-unfounded ruling from `/?view=rulings`.

**Q13. Lawyer override.** IMPLEMENTED.
- On the ruling page the lawyer clicks "confirm relevant", "not relevant" or "undo". That calls `POST /api/rulings/{id}/relevance` (`main.py:132`, `src/suva_app/feedback.py:36-78`).
- In one transaction it writes:
  - `labels` (label_set `expert_override`, value, created_by, created_at);
  - `relevance_events`, append-only (status before and after, prediction id, score shown, reason, comment, actor, time; `db/migrations/004_relevance_events.sql`).
- **The DB holds 0 relevance events today:** make one during the demo.

## 4. How Apertus is used (slide 7)

**Q14. Every AI job.** IMPLEMENTED. Endpoint: the organisers' Keera gateway (CSCS-hosted Apertus), `https://gateway.keera.ch/api/v1`, OpenAI-compatible, set through `LLM_BASE_URL` / `LLM_API_KEY`.
- Every call runs at temperature 0 with no `top_p`; the default model is `apertus-v1-5-70b`, thinking off.
- The code accepts any Apertus v1.5 id, so 8B also runs (`src/llm/config.py:86-92`).

| Job | Model | Key settings | Prompting |
|---|---|---|---|
| Gate 1 matter reading (`src/area_judge.py`) | 70B | 1 token, top 20 logprobs, first 6,000 characters | 8-option list, zero-shot |
| Six triage readings (`src/triage/readings.py`) | 70B | 1 token each, top 20 logprobs | rubric with base rates, zero-shot; ruling first, question last |
| German summary (`src/summarize/summarize.py:307-318`, prompt v2) | 70B | max_tokens 1200, free text | 2 **fixed** Suva examples (`8C_177/2025`, `8C_224/2025`, "tone only"), glossary per area (`src/summarize/v2/glossary.json`), code-derived anchors, required terms and outcome |
| French summary | 70B | same | same, in French, with French examples |
| Repair (automatic) | 70B | same | up to 2 per language when a code check flags a critique; kept only if it reduces flags |
| Expert "Ask Apertus to revise" (`src/suva_app/workspace.py`) | 70B | same | 9 reasons (shorter, more detail, rule first, key point, cite considerations, terminology, align languages, wrong statement, other) |

- Examples selected by similar ruling exist only as experiment data (`data/trial_eval3/4`), not in the runtime.

**Q15. French is its own text.** IMPLEMENTED.
- A separate call from the source ruling, with a French prompt, French examples and French glossary. The prompt says "Write in French only, even if the ruling is in German or Italian".
- Evidence: `src/summarize/pipeline.py:15,100-102`; `summarize.py:222-232`.
- No translation step exists.

**Q16. Grounding.** **No sentence-to-passage links exist.** Code does verify parts of the text against the ruling (`src/summarize/finish.py:82-95`, `summarize.py:383-400`):
- it drops consideration numbers ("E. x") that do not exist in the ruling;
- it flags cited articles that are absent from it;
- it rebuilds the outcome sentence from the operative part;
- it flags Suva named where Suva is absent.

Facts are not checked. The v3 per-sentence trace (proposition, speaker, ruling sentence) is PLANNED.

**Q17. Compliance: every model.**

| Model | Where | Role | Open weights |
|---|---|---|---|
| Apertus v1.5 70B (instruct) | runtime and development | everything in Q14 | yes |
| Apertus v1.5 8B | runtime-capable (judges may set it); research comparisons | | yes |
| Apertus v1.5 70B thinking | development only (`research/arm_k_*`, `arm_n_*`), replayed; the client refuses new thinking calls | | yes |
| Logistic regression / XGBoost | ours, fitted locally | scorer / research baseline | n/a |
| multilingual-e5-large-instruct, bge-m3 | development only (`research/arm_c_embed.py`) | embedding experiments | yes (MIT) |
| pplx-embed-context-v1-0.6b, bge-m3 | listed in `MODELS.md` §1, **no runtime code loads them** | | yes |
| gpt-oss-120b; DeepSeek V4 Pro (meta-eval) | evaluation only, never called by `make run` | summary judge | yes (Apache-2.0 / MIT) |
| Claude Opus (Anthropic) | development only (coding agent) | code, research | **no, closed** (allowed in development, rule E2) |

- **No closed model or API runs at runtime.**
- No OCR, translation or reranker model is used.
- **Flags:**
  1. The `MODELS.md` §2 member rows are still "to be confirmed": each member must declare their tools.
  2. Whether a logistic regression over Apertus readings counts as "Apertus performs the core task" is not confirmed with the organisers (`docs/TRIAGE_PIPELINE.md` §1).
  3. The judge was run via a hosted endpoint (`JUDGE_BASE_URL`); that is fine for evaluation but must not appear as runtime.

**Q18. Fully on-prem / air-gapped.** *Estimate*: these hardware figures are general knowledge, not measured.
- **Software:** serve Apertus with vLLM (the gateway itself runs vLLM, per our gateway notes). It must return `top_logprobs`, or the six readings come back empty. Point `LLM_BASE_URL` at it; nothing else changes.
- **Hardware:**
  - 70B in bf16 needs about 140 GB of weights: 2× 80 GB GPUs (H100/A100), more for long contexts. FP8 fits about one 80 GB GPU.
  - 8B (about 16 GB) fits one 24–48 GB GPU.
- **Air-gapped caveat:** the refresh needs internet for bger.ch, HF and entscheidsuche. In a gap, rulings must be imported as files. Everything else runs offline, and `make run` replays cached answers without a gateway.

## 5. Summaries and UI (slide 8)

**Q19. UI features.**
- **Ruling text beside DE and FR summaries:** PARTLY. The text is on the left; the relevance card, the DE card and the FR card are stacked on the right (`src/web/src/components/RulingPage.tsx:119-185`). Not three columns.
- **Inline editing and save:** IMPLEMENTED. "Save" and "Save and confirm" (`SummaryCard.tsx:52-83`) call `PUT /api/rulings/{id}/summaries/{lang}`.
- **Summarise any other ruling:** IMPLEMENTED. A "Generate" button appears on rulings without a summary (`RulingPage.tsx:158`) and calls `POST /api/rulings/{id}/summaries`. It needs a live gateway; replay works only for cached rulings.
- **Source-passage highlighting:** PLANNED.

**Q20. Screenshots.** The app uses query-string views, not routes (`src/web/src/lib/views.ts`).
- **Restart the server first.** The one on `http://127.0.0.1:8001` started at the moment of the merge, and its ruling API returns no relevance card. Run `make serve` in this worktree; DB on port 54330.
- **(a) Ranked list with scores:** `/?view=inbox` (sorted by score) or `/?view=rulings&sort=score&order=desc`.
- **(b) Explanation:** `/?ruling=4951` (8C_681/2025). The relevance card is at the top right; `/?view=scoring` shows the rule table.
- **(c) Both summaries and a source link:** the same `/?ruling=4951`, which has DE and FR. Highlight the "Open on bger.ch" link; that is the only source link.
- Others with both summaries: 4741 (8C_703/2025), 5054 (8C_686/2025), 4711 (8C_256/2025).

## 6. Learning loop (slide 9)

**Q21. What is saved.** IMPLEMENTED, in PostgreSQL.
- **Relevance:** see Q13.
- **Summary edit:** a **new** `summaries` row (origin `expert`, `parent_id` pointing at the previous version, version +1); the old row is kept with `is_current=false`. A `summary_events` row records `edit`, `before_id` and `after_id`.
- **Confirming:** sets `confirmed_at` and `confirmed_by`, and an unchanged confirm is recorded as such.
- **Revise clicks:** recorded as `summary_events` with the reason.
- References: `src/suva_app/workspace.py:70-91`, `db/migrations/002_model_output.sql`, `005_summary_workspace.sql`.
- A Learning page (`/?view=learning`) counts these records.
- **Today the DB holds 0 relevance events and 0 summary events.**

**Q22. Retraining.**
- **Classifier refit on expert labels:** **PLANNED.** `make refit` prints STUB (`src/cli.py`). The scorer trains only on Suva's list (`src/triage/pipeline.py:61-65`).
- **Apertus fine-tuning / LoRA:** **PLANNED, not started.** No code exists; `docs/ARCHITECTURE.md:154` lists fine-tuning under "Not doing".
- **Accurate pitch line:** "every expert decision is stored as a labelled example, ready for refitting."

## 7. Results (slide 10)

**Q23. Triage metrics.** MEASURED, `results/triage_pipeline.json`, reproduced today with `make triage` (REPLAY, identical numbers).
- **Recall** 55/59 = 0.932 · **precision** 55/120 = 0.458 · **F2** = 5·55/(4·59 + 120) = **0.772**.
- **Protocol:** fit on one quarter, list 40% of the other quarter's core rulings, pool both folds.
- **Per quarter:**
  - tested on Q1/2026: 29 of 31 found, 66 submitted;
  - tested on Q4/2025: 26 of 28 found, 54 submitted.
- **Limits:**
  - with 59 positives, one ruling moves recall by 0.017;
  - the 95% interval on F2 is about ±0.08;
  - the design was developed on the same two quarters.
- Gate 1 alone has a recall of 59/59.

**Q24. Q2/2026 list size.** MEASURED: **76** (decision-date Q2, run 26).
- By publication date: 78. Either date: 96.
- **No exported submission file exists:** export it from `predictions` before submitting.

**Q25. Summary quality.**
- **LLM judge:** MEASURED, `results/judge_run_pipeline_v1.json`. Judge gpt-oss-120b, rubric judge-v3, 42 summaries of 21 rulings.
  - Mean score 0.71 (DE 0.65, FR 0.77).
  - "Usable" 31%, i.e. 13 of 42 (DE 3/21, FR 10/21).
  - Overlap with Suva's own summary (R1) passed for 1 of 42.
  - **Caveat:** rubric v3 was never validated on known-label cases (`docs/CLEANUP_HANDOFF.md:219-221`), and no human-agreement κ exists.
- **Code checker:** MEASURED, `docs/SUMMARY_V2.md`. On 100 fiches, 93 had no flags and 7 were flagged; no person read them.
- **v3 summariser:** not measured.

**Q26. Cost and runtime.** *Estimate*, built from measured per-call token counts (`data/derived/llm/llm_calls.jsonl` and `replay/llm/cache`) and measured Q2 volumes.
- **Measured per call:**
  - a triage reading is about 4,535 input tokens and 1 output token (2,425 cached calls);
  - a summary call (v2) is about 6,002 input tokens and 155 output tokens (161 calls).
- **Monthly volume** (Q2 ÷ 3):
  - about 700 rulings;
  - about 140 pass Gate 1;
  - about 44 core rulings, read 6 times each, so about 264 readings;
  - about 25 listed rulings, each with 2 summaries plus 0–4 repairs, so 50–150 summary calls.
- **Tokens:** readings about 1.2 M input; summaries 0.3–0.9 M input and 8–23 k output; the Gate 1 reading for about 16 rulings a month is negligible. **Total about 1.5–2.1 M input tokens per month.**
- **CHF:** UNKNOWN. The repo has no gateway price.
  - Formula: CHF/month ≈ 2 M × (price per M input tokens) + small output.
  - Illustration only, not a quote: at a hypothetical CHF 1 per M tokens it is about CHF 2/month.
- **Self-hosted:** cost is dominated by keeping a GPU node; the monthly load is a few hundred calls, i.e. minutes of GPU time.
- **Runtime of one refresh:**
  - **Measured:** 3.5 s for the incremental ingest, 12 s for replayed scoring.
  - **Live daily run:** UNKNOWN. For a typical day (about 30 rulings, 2 core, 1 listed) it is about 12 readings plus 2–6 summary calls; at the noted about 34 s per 70B summary (`docs/STATE.md` §3, estimate) that is roughly 1–4 minutes (*estimate*).

**Q27. Repo, licence, name.**
- **Repo:** https://github.com/Apertus-NGA/suva-NGA (public). This worktree's branch `reserve/full-pipeline` is local only; the pitch must match what is on GitHub.
- **Licences:**
  - code: Apache-2.0 (`LICENSE`, but its copyright line is still the placeholder "Copyright 2026 Your Team", `LICENSE:189`);
  - docs: CC-BY-4.0;
  - datasets: CDLA-Permissive-2.0 (PROPOSED, `README.md`).
- **Team name:** not in the repo (`README.md` still says "Add your team name"; `docs/STATE.md` has `<to fill>`).
- **Product name in the UI:** "Case law" / "Rechtsprechung" / "Jurisprudence" (`src/web/src/lib/i18n.tsx:13`); the HTML title is "Suva · Case law".

## 8. Claims to verify

| Claim | Verdict | Evidence |
|---|---|---|
| a. Sources tried in priority order with automatic fallback | **PARTLY** | All three run every time and are merged by tier; a failed source makes the run `partial` (`src/suva_data/ingest.py`). Not try-then-next |
| b. Gate 1 deterministic and tuned for recall | **PARTLY** | Recall-tuned, TRUE: 59/59, and failures keep the ruling. Deterministic code, except about 2% of rulings read by Apertus at temperature 0 (`src/area_judge.py`) |
| c. Feature extraction with a fixed schema at temperature 0 | **PARTLY** | Temperature 0: TRUE (`src/llm/client.py:161`). Fixed set of six questions with one-token answers read by probability: no JSON schema |
| d. Gate 2 is logistic regression, every score split into per-feature reasons | **TRUE** | Sign-constrained LR (`src/triage/scorer.py`); contributions stored per prediction and shown in `RelevanceCard.tsx` |
| e. Every summary statement links to its source passage | **FALSE** | No sentence links; code only checks that cited E./articles exist. v3 trace is PLANNED |
| f. French generated independently, not translated | **TRUE** | Separate call from the ruling with French prompt and examples (`src/summarize/pipeline.py:100-102`) |
| g. Every override and edit saved as training data | **PARTLY** | Saved: `labels`, `relevance_events`, versioned `summaries`, `summary_events`. Not yet used: `make refit` is a stub, no LoRA |
| h. Nothing closed at runtime; deployable Swiss/on-prem | **TRUE / PARTLY** | Runtime is Apertus only via `LLM_BASE_URL` (TRUE). On-prem works by pointing it at a self-hosted vLLM with logprobs (not tested). Air-gapped refresh is impossible without file import |

## Commands used

- `uv run python -m src.triage.pipeline --mode replay` (via `make triage`)
  - REPLAY, 12.1 s.
  - It rewrote `results/triage_pipeline.json` without `run_id`; I restored the file with `git checkout`, and no numbers changed.
- DB counts: `docker exec suva-nga-reserve-db-1 psql -U suva -d suva -c "…"` on `rulings`, `predictions` (`is_current`), `labels`, `ingest_runs`, `summaries`, `relevance_events`, `summary_events`.
- Card: `relevance.explain(main.db.connect(), 4951)`.
- Token averages: a Python pass over `data/derived/llm/llm_calls.jsonl` (`prompt_version='v2'`) and `replay/llm/cache/*/*` (`usage`).
- No gateway or other paid API was called.
