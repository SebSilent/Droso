# AGENTS.md — onboarding for autonomous agents working on Droso

Droso is a hybrid agent: **a sparse associative memory bound to a small language model, with a connectome
layer for housekeeping.** Canonical notes: <https://sebsilent.github.io/Droso/> · repository:
<https://github.com/SebSilent/Droso>.

**Read this before you change anything, and read §4 before you report anything.** This project does not
disagree about results; it records them. An agent that produces a number without a named artifact, or that
"improves" something already closed, has done damage even when the test suite stays green.

---

## 1. Core architecture and entry points

### 1.1 The process you are asked to change

| what | where | notes |
|---|---|---|
| House entry point (HTTP dashboard, `localhost:7773`) | [`run_house.py`](run_house.py) | 123 lines. Starts the connectome house. |
| The house / HTTP interface | [`world/connectome_house.py`](world/connectome_house.py) | ~2,179 lines. Also [`world/reasoning_agent.py`](world/reasoning_agent.py), [`world/meta_controller.py`](world/meta_controller.py) |
| Config and credentials | [`config_loader.py`](config_loader.py), [`config/`](config), [`credentials.py`](credentials.py) | `credentials.py` is kept **outside** the repository. |

### 1.2 Sparse associative memory (the "fast weight" store)

| what | where |
|---|---|
| Concept space, predictor, **binder** (role-frame convolution over a fixed-dimension concept space) | [`organs/higher_cortex.py`](organs/higher_cortex.py) — `ConceptSpace` at line 86, `bind()` at line 128, `row_is_ask()` at line 50 |
| Cross-session **delta** write/replay (the mechanism that carries teachings across a session boundary) | same file: `save_delta()` line 1082, `apply_delta()` line 1116 |
| Testimony-freshness sort key, absence licence, coverage exclusion | [`organs/neural_language.py`](organs/neural_language.py) — `freshness_key()` line 58, `_absence_licence()` line 159, `_coverage_excluded()` line 107 |
| Memory organs (episodic / semantic / procedural façade) | [`organs/memory.py`](organs/memory.py) — `EpisodicMemory` line 9, `SemanticMemory` line 36, `ProceduralMemory` line 77, `MemoryOrgan` line 169 |
| Working memory | [`organs/working_memory.py`](organs/working_memory.py) (96 lines) |
| Sparse encoding of input text (hash → sparse pattern) | [`connectome/engine.py`](connectome/engine.py) — `text_code()` line 18, `HybridEngine` line 49 |

### 1.3 Small-language-model binding

| what | where |
|---|---|
| The language organ that the memory is bound to | [`organs/neural_language.py`](organs/neural_language.py) (~6,900 lines — **read the section you need, not the file**) |
| External-model tool wrapper | [`organs/llm_tool.py`](organs/llm_tool.py) — `LLMTool` line 6 |
| HTTP oracle / knowledge channel | [`organs/api_oracle.py`](organs/api_oracle.py) |
| Tokenizer, stemmer, surface forms | [`organs/tokenizer.py`](organs/tokenizer.py), [`organs/stemming.py`](organs/stemming.py), [`organs/english_surface.py`](organs/english_surface.py) |
| Generation driver used by the experiment batteries | [`tools/run_generation.py`](tools/run_generation.py) |
| The learning benchmark instrument (teach / live / reasked / restarted phases) | [`tools/electric_learn_bench.py`](tools/electric_learn_bench.py) (~1,216 lines) |

### 1.4 Connectome housekeeping layer

| what | where |
|---|---|
| Substrate construction from the BANC v888 source tables | [`connectome/substrate.py`](connectome/substrate.py) — `CoreGraph` line 30, `build_core_graph()` line 105 |
| Rate dynamics | [`connectome/rate_core.py`](connectome/rate_core.py) — `RateCore` line 35, `CoreParams` line 14 |
| Engine parameters and the hybrid engine | [`connectome/engine.py`](connectome/engine.py) |
| Clock, paths, provenance | [`connectome/clock.py`](connectome/clock.py), [`connectome/paths.py`](connectome/paths.py), source tables in [`connectome/data/`](connectome/data) |
| Action space | [`core/action_space.py`](core/action_space.py) |
| House control and hygiene tools | [`tools/housectl.py`](tools/housectl.py), [`tools/restart_house.py`](tools/restart_house.py), [`tools/state_hygiene.py`](tools/state_hygiene.py), [`tools/temp_clean.py`](tools/temp_clean.py) |
| Non-normative scratch area | [`organs/tempstore.py`](organs/tempstore.py) — `_tmp/` is gitignored and **is not evidence** |

---

## 2. Design and project notes

In the repository (primary; these are the files the numbers came from):

| topic | path |
|---|---|
| Cross-session recall design | [`docs/cross_session_design.md`](docs/cross_session_design.md) — "Cross-session memory: mechanism map and lever design" |
| Speech log | [`docs/speech_log.md`](docs/speech_log.md) is a **redirect stub**; the real log is [`docs/archive/experiment_log.md`](docs/archive/experiment_log.md) |
| Benchmark findings (why the warm scripts fail) | [`docs/benchmark_findings.md`](docs/benchmark_findings.md) |
| Debt log | folded verbatim into [`docs/archive/experiment_log.md`](docs/archive/experiment_log.md), section **"Debt log, folded in (2026-10-26)"** at line 520 |
| Frozen primitive-mining criteria | [`docs/mine_criteria.md`](docs/mine_criteria.md) — status **FROZEN 2026-07-30**, written before the miner ran |
| Repository state, harnesses, last recorded numbers | [`docs/STATE.md`](docs/STATE.md) |
| Handover: objective, commands, boundaries | [`docs/HANDOVER.md`](docs/HANDOVER.md) |
| Open experiment designs | [`docs/answer_path_repair_design.md`](docs/answer_path_repair_design.md), [`docs/coverage_gate_repair_design.md`](docs/coverage_gate_repair_design.md), [`docs/selection_design.md`](docs/selection_design.md), [`docs/open_learning_design.md`](docs/open_learning_design.md), [`docs/capability_first_plan.md`](docs/capability_first_plan.md), [`docs/h4_updates_counter_design.md`](docs/h4_updates_counter_design.md) |
| The "electric" result and hazard series | [`docs/electric_result.md`](docs/electric_result.md), [`docs/electric_generalisation.md`](docs/electric_generalisation.md), [`docs/electric_c2_consolidation.md`](docs/electric_c2_consolidation.md), [`docs/electric_c2_hazard.md`](docs/electric_c2_hazard.md), [`docs/electric_c3_longevity.md`](docs/electric_c3_longevity.md), [`docs/electric_c4_live.md`](docs/electric_c4_live.md) |
| Program doctrine (standing rules R1–R11, R17) | [`experiments/MP-E9/plan_extract/DROSO_Master_Plan_v1_2.md`](experiments/MP-E9/plan_extract/DROSO_Master_Plan_v1_2.md) §4, line 132; **R17** at line 147; rules R12–R16 absorbed by reference at line 149 |
| Current PI decision sheet | [`docs/pi_decision_sheet_2026_11_06.md`](docs/pi_decision_sheet_2026_11_06.md) (supersedes [`docs/mp_e10_pi_decision_brief_consolidated.md`](docs/mp_e10_pi_decision_brief_consolidated.md) **by reference**; the brief stays sealed) |
| Per-experiment ledgers (the authoritative record) | [`experiments/G0-prime/registration.json`](experiments/G0-prime/registration.json), [`experiments/MP-E8/registration.json`](experiments/MP-E8/registration.json), [`experiments/MP-E9/registration.json`](experiments/MP-E9/registration.json), [`experiments/MP-E10/registration.json`](experiments/MP-E10/registration.json), [`experiments/MP-E12/registration.json`](experiments/MP-E12/registration.json) |
| Evidence artifacts | [`docs/evidence/`](docs/evidence), per-experiment `experiments/<ID>/results/` |

On the site (rendered mirrors of the same records, for reading rather than citing):
[STATE](https://sebsilent.github.io/Droso/STATE.html) ·
[Speech log](https://sebsilent.github.io/Droso/archive/experiment_log.html) ·
[Cross session design](https://sebsilent.github.io/Droso/cross_session_design.html) ·
[Benchmark findings](https://sebsilent.github.io/Droso/benchmark_findings.html) ·
[Mining criteria](https://sebsilent.github.io/Droso/mine_criteria.html) ·
[Selection design](https://sebsilent.github.io/Droso/selection_design.html) ·
[Repository index](https://sebsilent.github.io/Droso/) — built by
[`tools/build_gh_pages.py`](tools/build_gh_pages.py) from [`tools/gh_pages_static/`](tools/gh_pages_static).

**Cite the repository file, not the rendered page.** The site is a build product.

---

## 3. Current priorities and unverified debt

### 3.1 Open, named, and still true as measured

1. **`_oracle_sandbox_hook` is called by a test and defined nowhere.** Recorded in
   [`README.md`](README.md) "Known open items" (line 149) and restated in
   [`docs/STATE.md`](docs/STATE.md) line 250. The test at
   [`tests/test_connectome_house.py`](tests/test_connectome_house.py) line 694 no longer calls it — it now
   records that it *used* to. **The unresolved question is not the missing symbol; it is whether any live path
   lets the external model execute actions directly** rather than returning text that is separately verified.
   [`tools/triage_failures.py`](tools/triage_failures.py) line 83 notes that the error was previously being
   reported as "no missing symbol" — a triage blind spot, worth a regression test.
2. **Debt 6a — build-time writes defeat the live-file guard.** Recorded at
   [`docs/archive/experiment_log.md`](docs/archive/experiment_log.md) line 725 as *"design, applied next"*.
   Two entry points still snapshot **after** build: `main()` in
   [`tools/converse.py`](tools/converse.py) (line 682; `_tree_snapshot` is defined at line 225) and
   `run_phase()` in [`tools/benchmark_cross_session.py`](tools/benchmark_cross_session.py) (line 67, which
   calls `converse.build(...)` at line 81). The fix shape already exists in
   [`tools/serve.py`](tools/serve.py) and [`tools/drift_check.py`](tools/drift_check.py): move the snapshot
   before `build()`, and key the root-level `banc_brain.npz` on **content** (zip member CRC-32s and sizes), not
   `(size, mtime_ns)` — `np.savez` embeds member timestamps, so mtime churns on a no-op rewrite.
3. **Debt 2 — Observatory port-collision arithmetic is not reconstructible**
   ([`docs/archive/experiment_log.md`](docs/archive/experiment_log.md) line 543). The tests exist at
   [`tests/test_connectome_house.py`](tests/test_connectome_house.py) lines 1006 and 1060 (the debt log writes the second as 1066, which is a line inside that test's body rather than its `def`); the batch counts
   (365 → 367 → 372) cannot be re-derived. Do not "fix" this by re-running history you cannot reproduce.
4. **Debt 4 — SAN global decay** (line 577) is an *observation*; the mechanism was measured and the consolidator
   landed 2026-10-27. Read the entry before treating it as open or closed.
5. **`requirements.txt` is unpinned.** Ruled yes for pinning, and the ruling explicitly *"authorises the pinning;
   it does not perform it"*. The interpreter is a component of every journal seal, so this is not cosmetic — see
   [`experiments/G0-prime/registration.json`](experiments/G0-prime/registration.json) key `requirements_txt`,
   and the lockfile that now exists at [`experiments/G0-prime/results/requirements.lock.txt`](experiments/G0-prime/results/requirements.lock.txt).

### 3.2 Closed — do not "improve" it

**G0-prime is CLOSED, conditional** (R13(a) per D-G0P-02). Its exclusions (`learn/1/reasked`,
`learn/1/restarted`) and the `noise_floor_verdict = NOT REPRODUCIBLE` caveat travel with every bench number.
The plan says it directly: *"Agents must not re-run, re-measure, or 'improve' the closure."*

### 3.3 Bounded tasks suitable for autonomous work

Each is scoped, verifiable without touching a sealed artifact, and produces a report rather than a claim:

- Implement debt 6a (item 2 above) and add a test that a no-op rewrite does not trip the guard.
- Write the triage regression for the `_oracle_sandbox_hook` class of error (item 1).
- Pin `requirements.txt` from the existing lockfile and re-verify the suite — **no behavioural claim attaches to it.**
- Enumerate every caller of `save_delta` / `apply_delta` and document which paths can silently drop teachings.
- Audit the `_tmp/` and `state/backup_pre_consolidate_*` directories and document what is normative versus scratch.

**Not for autonomous work, under any circumstances:** the answer path, the coverage gate, the arbiter, the
selection scoring contract, the frozen mining criteria, or any file under `experiments/*/results/` that is
already sealed. Those need a dated ruling.

---

## 4. Verification and benchmark rules

### 4.1 The suite

```bash
python -m pytest tests -q
```

Python for the recorded measurements is **3.10** (`py -3.10`); a bare `python` here is 3.12 without the
dependencies — see [`README.md`](README.md) line 173. A **covering** run is produced by
[`tools/suite_manifest.py`](tools/suite_manifest.py), which records `collected`, `executed`,
`collected_not_executed`, `pytest_returncode`, `git_head`, `git_dirty` and wall-clock:

```bash
python tools/suite_manifest.py --out experiments/<ID>/results/suite_manifest_<tag>.json
```

**A suite result with no commit attached is a number about no tree.**

Rules that bind you:

- **Run it once.** Do not re-run to chase a greener total. If it is red, report **which test**.
- **Seal the manifest after it is produced, never before.** A sealed path that does not exist yet guarantees the
  seal tests fail — that failure mode is recorded in [`docs/STATE.md`](docs/STATE.md).
- **A red run is landed as red.** Label it not-covering; do not delete it and do not restate it as covering.
- **Current covering position, as recorded:** there is **no green covering run at HEAD**. The badge in
  [`docs/STATE.md`](docs/STATE.md) line 3 is deliberately amber. The newest covering run is
  `experiments/MP-E10/results/suite_manifest_head_e554987.json` — 1,485 collected, 1,485 executed, 1 failure,
  6 skipped, rc 1, 1,009.25 s — failing on the licensed-absence intermittence, not on the seal.

### 4.2 Benchmarks and behavioural claims

- **R17 — no behavioural claim without a floor.** Before any single-run claim at a tier (treatment effect,
  migration count, breach tally, retention delta), a **fresh-vs-fresh pair** must exist: two full runs of the same
  arm, same tier, same instrument bytes, no treatment difference. A figure without a floor is an **instrument
  finding, not a result**. Plan §4 line 147.
- **Instrument bytes are part of the measurement.** Quote the `harness_sha256` of the run, and check it matches
  the bytes the floor was measured on. Two runs on different bytes are not a pair.
- **Offline and exclusive.** Benchmarks run with `HYBRIDLLM_OFFLINE=1`
  (`python tools/task_battery.py`, `python tools/fitness.py --repeat 6` — [`README.md`](README.md) line 196),
  and the machine is **not shared** during a run: these arms read wall-clock time.
- **Held-out recall** is graded by [`tools/heldout_eval.py`](tools/heldout_eval.py) over the 24-ask scripts
  (`tools/scripts_heldout.json`, `tools/scripts_fresh.json`); `--independent` builds a fresh house per ask so one
  ask cannot move another. Use [`tools/diagnose_heldout.py`](tools/diagnose_heldout.py) and
  [`tools/diagnose_recall.py`](tools/diagnose_recall.py) before proposing a fix.
- **Noise floor**: [`tools/bench_noise_floor.py`](tools/bench_noise_floor.py),
  [`tools/noise_floor_report.py`](tools/noise_floor_report.py). Its verdict is recorded **NOT REPRODUCIBLE**;
  carry that caveat with any number you take from it.
- **Row migration** (what actually moved between two runs): [`tools/mp_e10_row_migration.py`](tools/mp_e10_row_migration.py).
  Compare on the full graded-row identity, not on aggregate scores.
- **Word provenance** — the registered content-word counter that fluency figures use:
  [`tools/word_provenance.py`](tools/word_provenance.py). Do not write your own counter; a different counter
  is a different quantity.
- **Guard scripts**: see [`README.md`](README.md) line 222. A retrieval or recall improvement is not accepted
  unless the guard set still passes — the guards are the reason several plausible levers are inert.

### 4.3 Provenance: the seal, and why your edit can break it

Every experiment ledger pins a set of files by their **git blob hash** at a named commit:

```bash
python tools/registration_seal.py experiments/<ID>/registration.json          # stamp
python tools/registration_seal.py experiments/<ID>/registration.json --check  # verify
```

Implemented in [`tools/registration_seal.py`](tools/registration_seal.py). Read its comment at line 787 before
you touch any path-matching logic — a rule that excludes by substring will eventually exclude the wrong thing, and
this project has the incident recorded.

**Ledgers are not sealed by other ledgers, and never list their own bytes.** Tests enforce this in
[`tests/test_g0_prime_instruments.py`](tests/test_g0_prime_instruments.py) (`test_no_registration_seals_its_own_bytes`
line 173, `test_no_registration_seals_another_registration` line 213) and
[`tests/test_registration_seal_coverage.py`](tests/test_registration_seal_coverage.py).

**Line numbers inside a ledger are perishable.** Every stamp rewrites the `harness_hashes` block, which shifts
every line below it. Cite a ledger by its **key path** (`open_decisions_for_PI.D-MPE10-14`), not by
`registration.json:386`, unless you re-resolved the line against the file in the same step you wrote it. The
read-back rule is enforced: a `file:line` written into a ledger must carry a needle and be verified by
[`tools/prose_coordinate_audit.py`](tools/prose_coordinate_audit.py).

### 4.4 What makes a claim admissible

A claim is admissible when a reader can reach a **tracked artifact in this repository** that names the command,
the commit, and the counters — in that order:

1. the **artifact** (`experiments/<ID>/results/*.json`) with its `git_head`, `git_dirty` and harness hash;
2. the **ledger entry** that registered it *before* the run, and any dated amendment after it;
3. the **sealed state** — `git_dirty_sealed: []` and one anchor across the five ledgers;
4. the **pointer** from the claim to that artifact, resolved against the file at write time.

Anything missing one of those four is an observation. Write it as an observation.

### 4.5 Editing discipline

- **Amendments are dated and additive.** Supersede by reference; never delete or silently rewrite a recorded
  value. `R5` keeps history; `R16` is the dated-amendment mechanism.
- **A registered budget is never raised after seeing the need.** Raising one is an R2 act and needs a ruling.
- **Pre-registration is not ceremony.** Several levers were killed by their own pre-registered prediction before
  they could contaminate a headline (plan §4, "Standing lesson (now R8/R17 case law)").
- **Ask before editing an instrument that published evidence quotes** — that includes the mining criteria
  (frozen), the graders, the held-out scripts, and any test whose assertion a sealed artifact cites. The open
  question of whether agents may do this at all is **D-MPE10-15**, and it is unanswered.
- **Do not commit or push unless asked.** If you do, run the pre-push inspection: no model weights (`*.pt`), no
  `armB_state` artifacts, no `_tmp/` paths, no `docs/HANDOVER.md`.

---

## 5. Where the open questions actually live

Three decisions currently gate further work, and none of them is an engineering question:

| id | question | why it blocks |
|---|---|---|
| **D-MPE10-14** | Which baseline does H2 (fluency) get scored against — the sealed cross-bytes artifact, or a same-bytes unreplayed control? | The two baselines give opposite readings. Choosing one changes what the hypothesis means. |
| **D-MPE10-15** | May two published instruments be edited so they can reach a bench house (`--state-root` on `heldout_eval`; a generation journal for the R6 probes)? | Until answered, H1 and R6 are un-instrumentable on bench configurations. |
| **D-MPE10-16** | Should the fragment-guard test tolerate both licensed-absence forms, or should the "no tier-120 run on a failing covering suite" rule bend? | The licensed-absence flip now turns the suite red at a ~5 % rate with no code change, which makes the rule fire on intermittence rather than regression. |

Their status strings are authoritative and are read from the ledger, not from this file. See
[`docs/pi_decision_sheet_2026_11_06.md`](docs/pi_decision_sheet_2026_11_06.md).

*Written 2026-11-06. Every path and line above was resolved against the files in the tree at that date; treat a
line number in a `registration.json` as stale unless you re-read it.*
