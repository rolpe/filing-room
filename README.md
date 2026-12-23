# filing-room

A first-look screening tool for US public companies, built for take-private deal teams and public-equity analysts. Add a company and filing-room reads its recent SEC filings, answers 39 screening questions with quotes that code has checked against the source, and drafts a screening memo. It runs on your own machine.

**How accurate is it?** I tuned the answering engine on two companies, froze it, then ran it once on a third it had never seen (Box). It got 35 of 39 graded answers right (89.7%; 95% interval 76–96%) and correctly said "not found" on all 4 questions the filings don't answer. That is one run on one company, against an answer key built from SEC data and answers Claude drafted and I checked. The app now uses a newer answer prompt that has been measured on the two tuning companies but not on Box. [Full results and limits](#how-accuracy-was-measured).

## What you get

- **39 findings** across ownership and governance, capital structure and allocation, revenue and customers, profitability and cash flow, people, and competition and risk. Each has a value, a period and the filing quotes behind it.
- **A status on every finding.** *Verified* means every quote was found in the filing, the model's confidence wasn't low, and the number doesn't conflict with the SEC's structured data where that can be checked. *To review* gives the reason it fell short, and you can mark it reviewed. *Not disclosed* means the answer wasn't found in the passages the model read, so it can be a miss.
- **The source, one click away.** Any finding, memo footnote or answer opens the filing passage with its quotes highlighted, plus a link to the document on sec.gov.
- **Up to five years of financials** from the SEC's structured (XBRL) data, as reported in each year's 10-K.
- **A screening memo** whose factual sentences cite findings. A second model checks each sentence against what it cites and marks the ones it can't support. Exports to Markdown and prints cleanly.
- **Q&A** on each company, answered only from its filings with the same quote check.
- **Notes, flags and review marks** on findings, and a CSV export with source URLs.
- **An Evaluation area** for developers: every recorded test run, each graded answer beside its filing passage, and a screen for checking the answer key by hand. Turn it off with `FILINGROOM_DEV_TOOLS=0`.

It reads the last two 10-Ks, last four 10-Qs, latest proxy statement and latest earnings release from SEC EDGAR, and nothing else. A company needs at least two 10-Ks, a 10-Q, a proxy statement and an earnings release on file, so recent IPOs and foreign issuers (20-F or 40-F) usually can't be screened.

## Run it

Needs [uv](https://docs.astral.sh/uv/), Node 22.12 or later, and an Anthropic API key.

```
cp .env.example .env      # then add ANTHROPIC_API_KEY, and your email in EDGAR_USER_AGENT (the SEC asks for one)
npm --prefix web install && npm --prefix web run build
./fr ui                   # http://127.0.0.1:8787
```

Coverage starts empty: find a company by name or ticker and confirm the cost to add it.

**Cost.** The app shows the estimated cost before every paid action and the actual cost after.

| | Estimate | Hard stop | Daily cap (change it in `.env`) |
|---|---|---|---|
| Screen a company (a few minutes) | about $1.25 | $2.50 | $3 (`RUN_MAX_USD_PER_DAY`) |
| Ask a question | $0.05; about $0.03 is typical | $0.25 | $1 (`UI_MAX_USD_PER_DAY`) |
| Run an evaluation from the app | shown before you start | $3 | $3 (`EVAL_MAX_USD_PER_DAY`) |

If the app closes mid-screening, resuming keeps the answers already paid for.

**Privacy.** The server listens on 127.0.0.1 only, rejects requests addressed to any other host (which blocks DNS rebinding), and requires a custom header on every POST (which blocks cross-site requests). Filing passages and your questions go to the Anthropic API; notes and results stay in `data/app/`.

## How it works

```
EDGAR ──fetch──> filings ──parse──> SEC items ──chunk──> keyword index (BM25)
                                                              │
question ──> retrieve 8 passages, plus the neighbors of the top 2
         ──> Claude Sonnet 5: answer, value, period, and verbatim quotes with passage ids
         ──> code checks that each quote appears in the passage it names
         ──> answered | not found | unsupported (no quote checked out)

findings ──> Claude Haiku 5.5: a one-line gist and cited points; code rejects any new number
         ──> Claude Sonnet 5: screening memo ──> Claude Opus 5: checks each sentence against its citations
SEC XBRL ──> five-year financials, and a cross-check of numeric findings
```

- **An invented quote can't pass.** Quotes are matched word for word, ignoring formatting such as case, spacing, dash style and `$` signs, and allowing "..." between pieces of the same passage. An answer with no matching quote is marked unsupported and scored wrong. This proves the quote is real, not that the answer reads it correctly.
- **No vector database.** Filings use consistent vocabulary and the checklist says where each answer should be, so keyword search was enough: for the numeric questions where this can be checked, the right number was in the retrieved passages 100% of the time on the tuning companies and 91% (10 of 11) on Box.
- **Few dependencies.** The backend is plain Python with a standard-library HTTP server, `anthropic`, `beautifulsoup4` and `lxml`. `langgraph` is used only by the optional agent mode. The frontend is React, TypeScript and Vite with hand-written CSS.

## How accuracy was measured

The engine was built as an experiment before it became a tool.

**Hypothesis:** an agent grounded in a company's public filings can answer a standard diligence checklist with cited, verifiable answers accurately enough to replace the first pass of diligence prep.

**Pass bar**, set in the first commit and unchanged since: on a held-out company, at least 85% of answers correct, at least 90% of citations supporting their answer, and "not in the filings" when that's the truth.

**Setup:** 40 questions on each of three companies: the 39 in the app plus one test question the filings can't answer. BILL and Rapid7 were for building and tuning. Box was not parsed or looked at until the system was frozen (git tag `frozen-for-holdout`), then run once.

| Box, held out (40 questions, 39 graded for correctness) | Result | Bar |
|---|---|---|
| Answers correct | **89.7%** (35/39; 95% interval 76.4–95.9) | ≥85% |
| Citations that support their answer | **100%** (33/33) | ≥90% |
| Said "not found" when the filings don't answer | **4/4** | all |
| Said "not found" when they do answer | 3 | – |
| Shown as *Verified* but wrong | 1 of 32 | – |
| Cost to answer all 40 questions | $0.99, plus $0.24 to grade | – |

**It met the bar on its point estimates.** With only 39 graded answers the interval runs from 76% to 96%, so the result is consistent with the bar but doesn't establish it.

**The main weakness is missed passages.** Three of the four misses were "not found" for something the filings do say. That is safer than inventing an answer, but it means *Not disclosed* needs a second look: on Box, 3 of the 7 "not found" answers were misses.

### Limits

- **Small samples, single runs.** Each result is one run, and answers vary between runs: in agent mode, one of 20 questions changed grade between two runs minutes apart.
- **The answer key was drafted by a model, then checked by one person.** Of 120 expected answers, 36 come from SEC XBRL data and 84 were drafted by Claude, each with its source quote or how it was searched for. On 2026-12-23 Claude compared all 84 with the filings again and flagged nine as doubtful; I read the filing passages for those nine and accepted its recommendation on each. I then checked the other 75 against their passages, with no changes. The 36 from SEC data are not marked as checked by a person.
- **The current prompt has no held-out result.** Box was run with answer prompt v1. The app now uses v2, measured on BILL and Rapid7 only.
- **A model does part of the grading.** Claude Opus 5 judges text answers and citation support. Numbers are graded by code.
- **The *To review* status didn't catch these errors.** In all five full runs since fix 4 below (three pipeline, two agent), every wrong answer appeared as *Verified* or *Not disclosed*, never as *To review*.
- **Free-form Q&A hasn't been measured.** The results cover the fixed checklist, whose questions come with search hints that typed questions don't have.

### What broke and how it was fixed

Changes were tested one at a time and logged in [CHANGELOG-evals.md](CHANGELOG-evals.md).

| # | Problem | Fix | Effect |
|---|---|---|---|
| 1 | A correct quote was rejected because the model added `$` signs the table didn't have | The quote check ignores `$` | 94.7% → 97.4% (38 questions) |
| 2 | BILL's headcount sat just *before* the best search hit | Also send the neighbors of the top 2 hits | 97.4% → 100%, at 21% more cost |
| 3 | 100% meant the test was too easy: mostly numbers read off tables | Expanded the answer key from 38 to 80 items, covering all 40 questions | A more honest baseline: 91.0% |
| 4 | "Most recent" questions were answered from an older 10-Q (Rapid7's recurring revenue and customer count) | Boost the newest filings and tell the model the newest wins | 91.0% → 93.6% |
| 5 | Missed Rapid7's CEO change, because the search covered only the proxy and 10-K | Include the sections and filings where recent changes appear | Fixed in a spot check |
| 6 | The memo called a 700/700/89 split "roughly even", and wrote "does not disclose" for things merely not found | New memo prompt: cite every source, check direction words, not found ≠ not disclosed | Unsupported memo sentences 4.0% → 1.9% |
| 7 | The SEC data behind the answer key missed Box's capitalized software ($6.1M of capital spending instead of $41.2M) | Cross-checked against the filing text and overridden | Fixed before the Box run |
| 8 | Some answers stated facts their quotes didn't cover | Answer prompt v2: quote every fact, no unrequested comparisons, "none" or "$0" counts as an answer | Fully supported answers 63 → 66 of 67; no clear change in accuracy |

Two lessons mattered more than the scores:

- **Right number, wrong sentence.** The answer on Rapid7's operating income had the correct value but said "up from $35.0M" when it had *fallen*. The numeric grader passed it; the memo's claim check caught it. Grading only the number misses errors in the prose around it.
- **Structured data isn't automatically the truth.** Companies tag the same line item differently in XBRL, so an answer key built from it still has to be checked against the documents.

### Results by run

| Run | Companies | Items | Accuracy as graded | Reviewed answer key | Citation support | Cost to answer |
|---|---|---|---|---|---|---|
| Baseline | BILL, Rapid7 | 38 | 94.7% | same | 93.8% | $0.75 |
| + `$` fix | BILL, Rapid7 | 38 | 97.4% | same | 96.9% | $0.75 |
| + neighboring passages | BILL, Rapid7 | 38 | 100% | same | 97.0% | $0.90 |
| Full checklist | BILL, Rapid7 | 80 | 91.0% | 92.3% | 92.5% | $1.93 |
| + newest filings first | BILL, Rapid7 | 80 | 93.6% | 94.9% | 94.0% | $1.91 |
| **Held out, frozen system** | **Box** | **40** | **89.7%** | **same** | **100%** | **$0.99** |
| Answer prompt v2 | BILL, Rapid7 | 80 | 96.2% | same | 98.5% | $1.99 |

"Reviewed answer key" regrades the recorded answers after the 2026-12-23 review; nothing was rerun. One correction moved a score: "not found" is now also accepted for Rapid7's 2025 buyback spending, because its cash flow statement has no repurchase line. The files in `results/` keep their original grades, so `./fr compare` and the Evaluation area show the "as graded" figures.

On the reviewed key, prompt v2 is one answer better than the run before it (75 against 74 of 78). That answer is Rapid7's CEO, which fix 5 had already corrected, so it isn't evidence for the prompt.

API spend on the whole project so far, including dead ends, is about $28.

## Agent and hybrid modes (command line only)

The app uses the pipeline above: code picks the passages and the model answers once. I also built and measured two alternatives. Both use the same quote check.

- **Agent mode** gives the model three read-only tools (search the filings, read a passage and its neighbors, list the filings) and lets it search in a loop, up to 6 model calls, 8 tool calls and 100,000 tokens per question. It gets none of the checklist's search hints. The loop is a small LangGraph state machine, with LangSmith tracing forced off.
- **Hybrid mode** runs the pipeline first and sends a question to agent mode only when the pipeline finds nothing or has no verified quote.

**Agent mode got more answers right, but not by enough to rule out chance.** Across all three companies it scored 113 of 117 against the pipeline's 109, with 6 answers better and 2 worse (sign test p = 0.29).

| Reviewed answer key | BILL and Rapid7: pipeline | BILL and Rapid7: agent | Box: pipeline | Box: agent |
|---|---|---|---|---|
| Answers correct | 94.9% (74/78) | 96.2% (75/78) | 89.7% (35/39) | 97.4% (38/39) |
| 95% interval | 87.5–98.0 | 89.3–98.7 | 76.4–95.9 | 86.8–99.5 |
| Citations that fully support their answer | 63/67 | 62/70 | 33/33 | 33/34 |
| "Not found" graded wrong | 2 | 0 | 3 | 1 |
| Shown as *Verified* but wrong | 2 of 65 | 3 of 68 | 1 of 32 | 0 of 33 |
| Cost per question | $0.024 | $0.030 | $0.025 | $0.029 |
| Mean time per question | 4.5 s | 7.9 s | 4.3 s | 7.2 s |

- **Where it helps:** four of its six gains were questions where the pipeline's single search missed the passage.
- **Where it hurts:** for BILL's customer count it stopped too early and gave a partial figure with high confidence, and it miscounted Rapid7's directors. Both quotes were real, so the app would have shown both as *Verified*.
- **What it costs:** about 1.2 times the pipeline and 1.7 times the time. Without prompt caching, the BILL and Rapid7 run would have cost about 2.1 times as much as the pipeline's.
- **What the comparison can't show:** the pipeline runs are from September and the agent runs from November, both using v1 of the answering rules. Agent mode has not been given v2. Both modes have now been run on Box, so it can't serve as a held-out company for later changes.

**Hybrid mode looked good on paper and showed no gain live.** Combining the recorded runs, it would have scored 113 of 117 at 1.3 times the pipeline's cost. That estimate is optimistic, because I chose the rule after seeing the results. Run live once, on the 13 BILL and Rapid7 questions where the pipeline had said "not found", it got 11 right: the same as the pipeline, where the estimate predicted 13. It fixed one answer and got another wrong. Thirteen questions can't settle whether it helps, but they do show the estimate isn't dependable.

The design, decisions and item-by-item findings are in [PLAN_AGENT.md](PLAN_AGENT.md).

## What I'd do next

1. **Finish checking the answer key by hand**, since every accuracy figure rests on it.
2. **Test on a new held-out company, with repeated runs.** Prompt v2 and hybrid mode both need this, and Box can no longer provide it.
3. **Recover missed passages.** This is the engine's main weakness. Hybrid mode is the first attempt.
4. **Grade the prose, not just the number**, so "right value, wrong direction" fails the checklist test instead of surfacing only in the memo.
5. **Use the Batch API for evaluations**, which don't need instant answers and would cost half as much.
6. **Add embeddings** only if keyword search stops being enough.

## Command line

`ask`, `run`, `memo` and `eval` call the API and cost money; the other commands below are free. Any single command stops at $3 (`FILINGROOM_MAX_USD`).

```
./fr add WK                  # add any eligible company: fetch, parse, index
./fr build BILL              # the same for a company already in config/companies.json
./fr ask BILL gov_activist   # one checklist question, or your own in quotes (~$0.02)
./fr run BILL                # full checklist -> runs/ (~$1)
./fr memo BILL               # memo from the latest run, with the claim check (~$0.15)
./fr eval --label my-change  # score BILL and Rapid7 -> results/ (~$2.40)
./fr retrieval               # is the right number in the retrieved passages?
./fr compare A.json B.json   # two results files side by side, with intervals
```

`ask`, `run` and `eval` also take `--mode agent` or `--mode hybrid`:

```
./fr ask BILL rev_total --mode agent         # prints every tool call (~$0.03)
./fr ask RPD comp_sayonpay --mode hybrid     # ~$0.02, or up to about $0.10 if it goes on to agent mode
./fr eval --mode agent --ids @golden/agent-subset-20.txt --label x    # -> results/agent/ (~$0.80)
```

A full 80-item evaluation in either mode costs about $3, so it needs `--full` and a higher `FILINGROOM_MAX_USD`. Box is refused by `run`, `memo` and `eval` unless you pass `--final`. `./fr <command> --help` lists the rest.

## Development

```
uv run python -m unittest discover -s tests -t .    # tests; no API calls
npm --prefix web run dev                            # frontend on :5173, against ./fr ui on :8787
```

To load an existing CLI run into a separate app store without paying for a new one:

```
FILINGROOM_APP_DIR=data/app-dev uv run python -m filingroom.dev_import BILL --run runs/<run>.json
```

Anything that changes what the model is sent gets re-measured with `./fr eval` before it's kept.

```
web/                       the app (React + TypeScript); ./fr ui serves web/dist
filingroom/                engine (edgar, parse, index, answer, memo) and app (server, store, findings, financials, present)
filingroom/agent/          agent mode; filingroom/hybrid.py is hybrid mode
checklist/checklist.json   the 40 questions, with labels, groups and search hints
prompts/                   every prompt, as plain files
golden/                    the answer key; manual.jsonl holds the drafted answers and their review state
results/                   one file per evaluation run; agent and hybrid runs are in results/agent/
CHANGELOG-evals.md         one line per run: what changed, what moved (agent runs: CHANGELOG-agent-evals.md)
PLAN_AGENT.md              agent and hybrid modes: design, decisions and findings
PRODUCT.md, DESIGN.md      product scope and design notes; approved mockups are in docs/mockups/
```
