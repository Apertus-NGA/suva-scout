# Technical report — `Suva Scout`, `NGA - Need GPUs for Apertus`

A deeper write-up than the README: what you built, how it works, and what the
numbers say.

- **Challenge partner:** Suva
- **Challenge:** Identification of relevant Federal Court judgements and preparation of a legal summary
- **Event:** On-site Zurich
- **Team:** `NGA - Need GPUs for Apertus` — Ivan Lecomte (`@TheDiRocco`, lead), Rabah Nini (`@Rabah`), Katherine Langille (`@KatieLangille`)
- **Demo:** <https://youtu.be/TL9me1PCdXk>

## 1. Summary

Every quarter Suva's lawyers read the new rulings of the Swiss Federal Supreme Court, pick the ones that matter for accident insurance, and write a short summary of each in German and in French. Suva Scout does the first pass. It loads the rulings, keeps those that could concern Suva, scores each one with the reasons behind the score, writes both summaries, and shows everything to the lawyer, who confirms, rejects or edits. The design is a division of labour: **Apertus reads, the code verifies, the lawyer decides, and the system learns from the lawyer's decisions.** Only Apertus v1.5 runs at runtime. The candidate filter kept every ruling Suva listed (59 of 59) <!-- results/triage_pipeline.json relevant_not_kept_by_layer1 0, training_relevant 59 -->. The relevance scorer, tested each time on a quarter it was not fitted on, found 55 of those 59 rulings (recall 0.932) in a list of 120, which gives F2 0.772 <!-- results/triage_pipeline.json out_of_quarter: relevant_found 55, relevant_total 59, recall 0.932, submitted 120, f2 0.772 -->. For the second quarter of 2026, the target of the challenge, it flags 76 rulings, delivered as a list with both summaries <!-- results/triage_pipeline.json by_quarter."2026 Q2".suspected_relevant 76; results/deliverables/Q2_2026_relevant_by_decided.csv (76 rows); results/deliverables/summaries_Q2_2026_flagged.json -->. No lawyer has graded the summaries yet (section 5).

## 2. Architecture

One pipeline over a PostgreSQL database, a small API and a React interface, all on one host. Apertus is reached through one endpoint, `LLM_BASE_URL`.

| Step | What happens | Who |
|---|---|---|
| 1. Load and refresh | Rulings come from the court's daily lists on bger.ch and two public mirrors. When sources disagree, the more official one wins and the conflict is recorded. A stored record is never overwritten. A refresh button loads what is new. | code |
| 2. Candidate filter | Keeps rulings by court division and legal matter, or because the text names Suva or accident insurance. Where code cannot read the matter, Apertus picks it from a fixed list; a failed call keeps the ruling. | code, Apertus for unclear matters |
| 3. Relevance score | Apertus 70B answers six narrow questions about the ruling. A logistic regression combines their consensus with eleven facts read by code (single judge, Suva is a party, and so on). Each of the twelve rules may push the score only in the direction a lawyer expects, and each rule's push is stored and shown. | Apertus reads, code scores |
| 4. Summaries DE and FR | Apertus names what the summary must say and who says it (the court, the lower court, a party), pointing at sentences of the ruling. Code checks that record. Apertus writes each language from the ruling, never from the other language. Code checks every sentence: language, no new article or number, speaker, and whether the ruling's sentence entails it. A failing sentence is repaired once or removed. | Apertus writes, code verifies |
| 5. Review | The lawyer sees the ruling, the score with its reasons, and both summaries with a confidence score computed by code; confirms or rejects relevance; edits and validates; asks for a summary of any other ruling. Each decision is stored with what the system had shown. | the lawyer |

Code: `src/suva_data/` (load), `src/courts.py` and `src/area_judge.py` (filter), `src/triage/` (readings and scorer), `src/summarize/v3/` (summaries), `src/suva_app/` (API), `src/web/` (interface), `db/migrations/` (tables). Diagrams: relevance steps in `docs/TRIAGE_PIPELINE.md` §2 and `docs/TRIAGE_SCORER_V2.md`; summary writer in `docs/V3.md` §2.

### Target architecture (mandatory)

**a) On-premise** is the target we built and ran. The project is two containers (`docker-compose.yml`): PostgreSQL with pgvector, and one app image; both base images are pinned by digest, built for `linux/amd64`, no GPU. The database listens on localhost only. Apertus is reached through `LLM_BASE_URL`: the CSCS / Keera gateway during the event, or the organisation's own OpenAI-compatible server. We ran it on laptops with the gateway; we did not run it against a self-hosted Apertus.

- **b) Air-gapped** — possible, not tested. The replay run makes no model call. For live use, the organisation serves the Apertus weights itself and sets `LLM_BASE_URL`; this repository ships no model server. The corpus must be carried in as a snapshot instead of being downloaded, and new rulings imported as files, because the refresh reads bger.ch and two mirrors.
- **c) Sovereign Swiss cloud** — the same two containers on a platform operated in Switzerland, with Apertus served in Switzerland (CSCS). Not tested.
- **Transfer to Azure** (bonus) — configuration is by environment variables, the app is one container image and the database is standard PostgreSQL with pgvector. No Azure deployment was written or tested.

| | Build time (connected machine) | Runtime |
|---|---|---|
| Images, packages | `python:3.12-slim`, `pgvector/pgvector`, pinned by digest; Python packages pinned by `uv.lock`; Node packages for the interface build (on the host: the app image has no Node) | none |
| Data | the corpus, downloaded once from the team's public Hugging Face dataset when the database is empty | none in replay; a refresh calls bger.ch, entscheidsuche.ch and Hugging Face |
| Model | none | the Apertus endpoint `LLM_BASE_URL`; it must return token log-probabilities |

No closed model and no other AI service at runtime.

## 3. Use of Apertus

- **Model:** `swiss-ai/Apertus-v1.5-70B` (gateway id `apertus-v1-5-70b`). The client accepts any Apertus v1.5 id, so `swiss-ai/Apertus-v1.5-8B` can be set; our numbers are for the 70B.
- **How it is used:** inference only. No fine-tuning.
- **Where it runs:** the organisers' Keera gateway during the event; any OpenAI-compatible endpoint set in `LLM_BASE_URL`.

| Job | How the answer is taken |
|---|---|
| Six readings per ruling: would the legal department include it; does the court make a reusable legal statement; four five-level scales on how much the ruling teaches beyond the case | one token each, read from its log-probabilities, never a number the model writes; standardised and averaged into one input of the scorer |
| Matter of a ruling when code cannot read it | one token among eight options |
| Summary: record of what to say, writing, sentence-by-sentence entailment check, repair | sentence ids and closed formats for the record; free text for the summary, then checked by code |

Apertus never supplies an identifier: docket numbers, dates, articles and links are read from the source by code. Every call goes through one client (`src/llm/`): temperature 0, a timeout, the served model checked against an allow-list of Apertus v1.5 ids, each request and answer logged, and a cache that replays a run without the gateway. Prompts: `src/triage/reading_prompts.py`, `src/area_judge.py`, `src/summarize/v3/`.

Apertus is one of the twelve inputs of the score, not the whole score: the other eleven are facts a program can read with certainty, and the lawyer has the last word.

Models not used at runtime (full list in `MODELS.md`): `openai/gpt-oss-120b` and DeepSeek V4 Pro, open weights, as evaluation judges of summaries during development <!-- results/judge_run_pipeline_v1.json judge_model; results/judge_metaeval_dev_deepseek.json -->; Apertus 70B thinking, in research experiments only; coding assistants, including a closed model.

## 4. Data

| Data | Source | Status | In git? |
|---|---|---|---|
| Rulings of the Federal Supreme Court | bger.ch daily lists; entscheidsuche.ch; Hugging Face `voilaj/swiss-caselaw` (OpenCaseLaw) | official texts, not protected by copyright in Switzerland (our non-lawyer reading, `docs/DATA.md` §8) | no; published as the team's dataset `suva-nga/bger-rulings` (`docs/DATASET.md`) |
| Suva's relevance list (two quarters) and 55 example summaries DE/FR | the organisers' template, `judgements/` | Suva's material, published by the organisers without a licence; not ours to license (`NOTICE`) | yes, unchanged |
| Recorded Apertus answers | our runs | ours | yes, `replay/llm/` |
| Our Q2/2026 list and summaries | our runs | ours | yes, `results/deliverables/` |

**Personal data.** Rulings are published anonymised but contain health information. We store and show the text as published and never add, infer or link personal data about anyone in a ruling. Suva's example summaries name their authors; our dataset keeps that field as data, as published in the template, and it is not used in any prompt.

**Consent.** We collected no data from people. Expert decisions made in the application during the event were the team's own.

**Labels.** Suva's list holds only the rulings Suva picked. We count every other ruling of those two quarters as not relevant, so a ruling Suva would have accepted but did not list counts against us.

## 5. Limitations

**Learning.** Every expert decision and summary edit is stored as a labelled example, and a page counts them. Refitting the scorer on them is not built (`make refit` is a stub); the scorer is fitted on Suva's list only.

**Relevance.**
- With 59 relevant rulings, one ruling moves recall by 0.017 (1 of 59).
- Both labelled quarters shaped the features, the prompts and the list size. The test fits the weights on one quarter and tests on the other, but the design saw both, so the numbers are optimistic. Only the Q2/2026 list is a true prediction.
- Apertus's share is modest: its consensus weighs 0.32 per standard deviation against 2.27 for the strongest code-read rule <!-- results/triage_pipeline.json rule_weights.consensus.weight 0.3245, rule_weights.area_iv.weight 2.2695 -->.
- Of 23 rulings Suva summarised in an earlier quarter, never used as labels, 16 score above the cut and 2 score very low <!-- results/triage_pipeline.json summarised_by_suva_not_in_training -->.
- A ruling the filter drops is shown as "not assessed", without a score or a reason. Only accident, military and disability rulings decided by more than one judge are read by Apertus; other kept rulings are scored from the facts.
- The rules of the filter are code; a lawyer cannot change them from the interface.

**Summaries.**
- No lawyer has graded them, and the current writer has no measurement on unseen rulings.
- The earlier writer was rated by an open-weights judge with an unvalidated rubric: 13 of 42 summaries usable (0.31; German 0.14, French 0.48) <!-- results/judge_run_pipeline_v1.json summaries 42, usable_share 0.3095, by_language de 0.1429, fr 0.4762 -->. That result is why the current writer exists; it says nothing about the current writer.
- The writer fails visibly: a sentence that fails twice is removed, the summary is marked for review, and the confidence score drops. Of the 96 Q2/2026 summaries exported, the German text fell back to the earlier writer for 3 and the French for 5 <!-- results/deliverables/summaries_Q2_2026_flagged.json writer_de: v3 92, v2 3, expert 1; writer_fr: v3 91, v2 5 -->.
- Italian rulings give the weakest summaries; grammar slips survive.

**Operation.** bger.ch challenges automated access, so a refresh may rest on the mirrors. A replayed run proves the code path, not the gateway; a ruling with no recorded answer gets no summary in replay. Without log-probabilities from the endpoint the readings are empty and the score rests on the facts. There is no scheduler: a refresh is started by hand. Not tested: a self-hosted Apertus, the air-gapped and cloud targets, the app container serving the interface (it needs the interface built on the host first).

## 6. Reproducibility

- **Commit:** code and recorded answers as of `0f57cdb` on the branch `reserve/full-pipeline`; the commits after it change only this report, the README and the licence line.
- **Hardware:** a laptop with Docker; no GPU. The model runs behind `LLM_BASE_URL`.
- **Determinism:** every Apertus call at temperature 0; the answers committed under `replay/llm/` reproduce the run without the gateway.

### Measured results

Recall first, then F2 = 5·TP / (4·N + submitted), N being the number of truly relevant rulings.

| Measure | Result |
|---|---|
| Candidate filter: Suva's listed rulings kept | 59 of 59, keeping 1,201 of 6,464 rulings <!-- results/triage_pipeline.json relevant_not_kept_by_layer1 0, kept_by_layer1 1201, rulings 6464 --> |
| Relevance, out of quarter (fit on one labelled quarter, list the other, pooled) | recall **0.932** (55 of 59), F2 **0.772**, 120 listed, precision 0.458 <!-- results/triage_pipeline.json out_of_quarter --> |
| — per quarter | 29 of 31 in a list of 66; 26 of 28 in a list of 54 <!-- results/triage_pipeline.json out_of_quarter.per_quarter --> |
| Apertus readings | 422 rulings read six times, 0 failed <!-- results/triage_pipeline.json core_rulings_read_by_apertus 422, apertus_readings_failed 0 --> |
| Q2/2026 list, by decision date | 76 flagged of 421 kept <!-- results/triage_pipeline.json by_quarter."2026 Q2" --> |

These numbers are from our live run on our own database (`results/triage_pipeline.json`, mode LIVE). A judge's replay on a fresh clone gives:

| Fresh clone, empty database, `SERVE=0 make run` (replay, no key) | Result |
|---|---|
| Rulings loaded from the public dataset | 6,055 |
| Kept by the candidate filter | 1,090 |
| Read by Apertus (answers replayed) | 377, none missing |
| Flagged as suspected relevant | 205 |
| Rulings with a German and a French summary | 943; of the 205 flagged, 202 |
| Kept rulings left without a summary (no recorded answer) | 147; of the 205 flagged, 3 |

Measured on 28 Nov on a fresh clone of this branch (the run prints these counts; they are not in a `results/` file). The counts are lower than in our live run above because the public dataset holds 6,055 rulings and our own database also holds rulings added by later refreshes.

### How to run

**Prerequisites:** git, Docker with compose, Python 3.12+ with [uv](https://docs.astral.sh/uv/), and Node (npm) to build the interface; without Node the API is served without the interface.

**Configuration:** copy `.env.example` to `.env`. Replay needs no key. For live calls set:

```
LLM_NAME      an Apertus v1.5 id, e.g. apertus-v1-5-70b or swiss-ai/Apertus-v1.5-70B
LLM_BASE_URL  endpoint base URL (OpenAI-compatible)
LLM_API_KEY   your API key
```

**Run:**

```
make run                         # replay: no gateway call; then serves http://127.0.0.1:8000
make run-live ARGS="--limit 5"   # real Apertus calls on a few rulings; ARGS="--all" for everything
make serve                       # the API and the interface only
make check                       # lint and tests
```

`make run` starts the database, loads the corpus from the team's public dataset when the database is empty, scores the rulings and writes the summaries from the committed answers, then serves the interface. Every output is labelled `LIVE` or `REPLAY`.

**Expected duration:** about 5 minutes for `SERVE=0 make run` in replay on a laptop, the download of the corpus included (measured twice on 28 Nov, fresh clone and empty database: 4 min 34 s and 3 min 30 s). A live run takes much longer and depends on the endpoint.


## License

Creative Commons Attribution 4.0 (CC-BY-4.0). All HackApertus projects are open-sourced.

## References

- HackApertus Zurich, Suva challenge template: <https://github.com/HackApertus/zurich-suva>.
- Apertus v1.5: <https://huggingface.co/swiss-ai/Apertus-v1.5-70B>, <https://huggingface.co/swiss-ai/Apertus-v1.5-8B>.
- OpenCaseLaw, dataset `voilaj/swiss-caselaw`; entscheidsuche.ch; Swiss Federal Supreme Court, <https://www.bger.ch>.
