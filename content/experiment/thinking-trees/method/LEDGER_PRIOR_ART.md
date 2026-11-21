# Prior art for the shared dead-end ledger (layer 3)

Question: what do solver research, weather data assimilation, distributed-sensing trust research and LLM agent memory teach us about a shared ledger of ruled-out approaches, and about the longer idea of many cheap devices feeding invalidations to an integrator?

Process: four explore-only agents, one per thread, spawned by the root after the layer-2 survey ([SURVEY_2026_11_21.md](SURVEY_2026_11_21.md)). Each had to say what it verified and what it recalled, and had to map findings onto the ledger's design problems. Design context is in [QUESTIONS.md](QUESTIONS.md) section 1.

Source caveat: the agents opened some pages (Wikipedia, arXiv abstracts, ECMWF and NHESS pages) but several key papers were seen only through summaries or snippets, some PDFs were unreadable, and a few URLs returned 404. The root opened none. Numbers below are leads, not facts.

## Reports

### nogoods: SAT, constraint solving, CEGAR (relevance 4/5)
- A learned clause is sound because it is a logical consequence of the original clauses, built by resolving a conflict with its antecedents. Adding it affects neither soundness nor completeness (Wikipedia, CDCL).
- Forgetting is safe in SAT only when the remaining formula still implies the clause, so it changes speed, not answers. Which clauses to drop is a heuristic: LBD (how many decision levels a clause spans); Glucose reportedly deletes about half the high-LBD clauses and keeps low-LBD "glue" clauses (memory; the PDF would not load).
- Parallel solvers (HordeSat) share only clauses that are consequences, prefer short ones within a fixed buffer, deduplicate with a Bloom filter, and reset filters periodically so clauses can be re-shared. LBD is local to a solver, so sharing filters based on it are unreliable (snippet).
- CEGAR checks whether a counterexample is real; if spurious it refines the abstraction instead of trusting it. Restarts clear the current path but keep learned clauses.
- Lessons for the ledger: (1) soundness needs a checkable justification; the LLM analogue is a replayable witness (failing command, test output, minimal repro, plus the conditions). (2) Prune by usefulness and generality, not age alone; cap size; share only short entries with a witness. (3) Mark entries verified or hint; a hint down-ranks a path, it never excludes it; spot-check by replaying witnesses. (4) Re-open excluded regions periodically or when conditions change. (5) The analogy breaks: no formal semantics, no implication check, no complete space; hidden context (model, prompt, environment) acts like LBD locality.
- Dead end: resolution and clause minimisation don't transfer. Most LLM dead ends can't be verified, so most entries land in the hint tier.
- Open: what is the cheapest replayable witness for a fuzzy failure, and how often can it be checked mechanically?

### assimilation: weather data assimilation (relevance 4/5)
- Source reliability is estimated from innovations: observation minus the model's background. Error variance and correlation come from those residuals (Desroziers diagnostic from memory; NHESS 2025 paper on crowdsourced stations).
- Bad data is modeled as a flat "anything goes" distribution mixed with the good one, so outliers are down-weighted smoothly, not cut; rare real events can still pull the analysis if corroborated (ECMWF tutorial, snippet).
- Source value is measured by denial experiments (withhold a source and re-run) or an adjoint-based sensitivity measure (FSOI); the two are largely consistent but impact depends on the other sources (ECMWF).
- Crowdsourced stations help only when bias-corrected, quality-controlled and thinned; unprocessed they degrade forecasts (AROME-France 2025: 3DVar 2m-temperature error +2.4%, humidity +4.5%; 3DEnVar -0.7 to -0.9%). Errors were correlated up to about 1-6 km, so one observation per roughly 8 km cell was kept; shared siting problems can leave correlation at any distance.
- The analysis is a weighted compromise between background and observations, weights set by their uncertainties: observations constrain the model, they do not replace it.
- Lessons for the ledger: (1) track per-source residuals against what later workers actually find; do not use self-reported confidence. (2) Soft down-weighting plus corroboration, and corroboration must come from independent sources, because buddy checks failed when neighbours shared a bias. (3) Run denial tests: re-run sampled tasks with source X hidden; cheap proxy is per-entry "saved vs misled" counts. (4) Thin by shared model, prompt or tool, not by distance. (5) An entry should shift the planner's prior, for example multiply an approach's odds down by a factor with an expiry, not delete a branch.
- Dead ends: no continuous state, linear observation operator or Gaussian error; no physics to supply a trustworthy background; no adjoint equivalent; distance-based correlation doesn't carry over; a negative is weaker evidence than a measurement.
- The agent says the mapping is its own: little primary theory was fetched.
- Open: what stands in for ground truth to compute innovations in a task space, and what a denial test costs relative to what it saves.

### trust: federated sensing, poisoning, truth discovery (relevance 4/5)
- Median and trimmed-mean aggregation give order-optimal error when a bounded fraction of workers is Byzantine (arXiv 1803.01498), but attackers who know the aggregator can still raise error (arXiv 1911.11815). Classic Byzantine agreement needs fewer than a third bad (Wikipedia); median-style methods tolerate more (memory).
- Truth discovery alternates between scoring claims by source trust and sources by claim truth; plain voting is a weak baseline and copied false values look like consensus, so copy detection is needed (Wikipedia).
- Sybil identities cheaply buy influence; defenses (identity validation, social graph, economic cost) are incomplete (Wikipedia).
- Text an LLM retrieves can act as instructions, and defenses are described as lacking (arXiv 2302.12173, abstract only).
- Federated averaging keeps raw data on the device and sends computed updates (arXiv 1602.05629); secure aggregation and differential privacy add noise and cost accuracy (memory).
- Lessons for the ledger: (1) guarantees need independent errors and a non-adaptive attacker. (2) Reliability learned from agreement needs overlap and independence; it fails under collusion, copying or sparse data. (3) Send aggregates or bounds, not raw data; privacy blurs fine detail and makes one source harder to audit. (4) The agent's own inference: a negative-only report is bounded, since a false "ruled out" can hide a good path but cannot inject a fake answer; but cheap poisoning is just a false negative, the harm is silent, and rare real successes get suppressed. Fix: scoped, expiring negatives plus random spot-checks. (5) Count independent groups, not devices, and cap per-group weight. (6) A ledger of LLM-written text is a new injection channel: store structured fields only (claim id, scope, bound, timestamp, evidence hash); quote any free text as untrusted.
- Dead ends: gradient-style robust aggregation (claims are discrete, not vectors); federated learning's privacy machinery is more than the ledger needs.
- Open: what re-test rate keeps hidden false negatives affordable when the poisoned fraction is unknown?

### failure-memory: LLM memory of failures (relevance 4/5)
- EET (arXiv 2601.05777, ACL 2026 Findings) confirmed from the abstract and HTML as success-only: it keeps validated-patch runs and drops failures as "limited reusable value". Cost down 19-55% (mean 32%), resolution down at most 0.2%, SWE-bench Verified, 3 agents. Entries are structured (task description, execution summary, pass, confidence with reason); retrieval is TF-IDF top-1 above a 0.15 similarity threshold; k=2-3 hurt; no expiry; store built once offline.
- Failures are stored elsewhere. Sentry (arXiv 2610.02994) keeps an external playbook and retrieves a lesson when a matching failure state occurs; it writes a lesson only if the agent later recovered; exposing the whole playbook lowered performance; +37% over its best baseline (not verified). Reflexion and ExpeL store verbal lessons for repeating the same task, so they transfer weakly to a shared, scoped, expiring ledger.
- Adding all runs, failures included, cut accuracy by about 4-12 points on every agent tested; strict verified-only admission was best and history-based deletion kept or improved accuracy (Xiong et al., arXiv 2505.16067).
- Agents copy retrieved records when the query is similar, so errors in records propagate (same paper).
- 2026 papers, seen only as snippets, report that LLM-written lessons degrade over time, that broad underspecified lessons hurt more, and propose falsification-gated writing.
- Lessons for the ledger: failures can be stored and help when entries are conditional, verified and sparse. Minimal design: 5-20 entries, each with approach, a narrow failure condition, evidence pointer, date and expiry; the reader matches on the condition and reads at most 1-3; every entry is written only after the failure is verified; entries are hints to re-test, not bans. No measured cost saving for a dead-end ledger was found.
- The gap you asked about is partly real and partly a limit of what was searched: Agent Workflow Memory, Voyager and Claude Code memory were not checked.
- Open: does a small, expiring, evidence-linked ledger save more cost than a stale entry costs by wrongly blocking a viable path?

## Convergence across the four

Same scoring rule as the survey: how many of the four agents independently raised it. Matching was done by the root by meaning.

| Finding | Agents | Score |
|---|---|---|
| Admit entries only with a checkable justification; split verified from hint | 4 | core (nogoods witness, failure-memory verified-only, trust spot-check, assimilation corroboration) |
| An entry should shift the prior or down-rank, not hard-exclude; it can be re-tested | 4 | core |
| Re-test a sample: replay witnesses, denial tests, random re-test rate | 4 | core |
| Count independent sources, not devices; correlated sources look like agreement | 4 | core (also survey agent verify, so 5) |
| Expire entries and periodically re-open excluded regions | 4 | core |
| Keep the store small and entries short; read only 1-3 | 3 | supported |
| Reliability from outcomes, not self-reported confidence | 3 | supported |
| Structured fields only; free text is an injection channel | 2 | supported by two agents, plus survey agents lateral and precedence |
| Measure each source's marginal value with denial tests | 2 | isolated; no one has measured it for LLM ledgers |

Dead ends, same scoring:

| Dead end | Agents | Score |
|---|---|---|
| The numeric machinery does not transfer: resolution proofs, linear observation operators and Gaussian error, adjoint sensitivity, gradient-style robust aggregation, differential privacy tuned for training | 4 | core. Only the structure transfers, not the math |
| No ground truth in a task space, so reliability and soundness need a stand-in (the witness problem) | 4 | core. This is the hinge of the whole idea |
| Reflexion and ExpeL style generic lessons | 1 | isolated |
| No measured saving for a dead-end ledger exists | 1 stated, 3 silent | isolated claim, but see open questions |

## What this changes

1. The hinge is the witness. Every agent ended on the same open question: what stands in for ground truth or a proof. Without a cheap, replayable check, entries are hints and the ledger is a soft prior, not pruning. The refute-versus-solve cost experiment (E4) is therefore the first thing to run, ahead of any multi-source work.
2. Two different ledgers are being conflated, and the prior art treats them differently:
   - Reasoning dead ends ("approach X fails under conditions C"). The model is nogood learning: the witness is a replayable failing run.
   - Physical observations (a fridge reporting a bound on temperature, a house sensor reporting load). The model is data assimilation: the witness is a calibrated sensor reading and its error is estimated from residuals. This is where the weather-balloon analogy fits best.
   A fridge cannot tell you that an LLM approach failed. It can constrain the world model an LLM plans over. The two meet in a planner that uses sensor-derived bounds as constraints and a reasoning ledger as hints.
3. The poisoning risk is mostly silent false negatives plus prompt injection through free text, not forged answers. Structured fields and random re-tests address both.
4. The ledger spec in PROMPTS.md section 4 and the experiments in QUESTIONS.md were updated to match.
