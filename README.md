# Affect Under Constraint

Code, specifications and results for a series of preregistered activation-steering studies on whether an instruction removes the influence of a conflicting affect-associated representation in a language model, or only masks its expression.

**Wider project:** this series is one part of an ongoing exploration of what happens to affect under constraint. For an overview and where to start reading, see [Computational Psychodynamics: A Checkpoint](https://statespacemind.substack.com/p/computational-psychodynamics-a-checkpoint).

**Papers:**
- Su, A. (2026). *Affect Under Constraint: Examining Expression and Persisting Influence in Language Models.* Synthesis of Studies 1–8, with an exploratory analysis of reasoning-trace length. [doi:10.5281/zenodo.24096561](https://doi.org/10.5281/zenodo.24096561) (all versions: [10.5281/zenodo.24095358](https://doi.org/10.5281/zenodo.24095358)); reviews on [aiXiv](https://aixiv.science/abs/aixiv.261110.000001).
- Su, A. (2026). *Affect Under Constraint: Persistence of a Steered Affective Representation in Instruction-Tuned Language Models.* Preprint (Studies 1 and 2). [doi:10.5281/zenodo.23182205](https://doi.org/10.5281/zenodo.23182205)
- Su, A. (2026). *Affect Under Constraint: A Steered Affective State Carries Forward Through a Language Model's Own Reasoning.* Preprint (Study 3). [doi:10.5281/zenodo.23323489](https://doi.org/10.5281/zenodo.23323489) (all versions; current v2: [10.5281/zenodo.23354704](https://doi.org/10.5281/zenodo.23354704))
- Su, A. (2026). *Affect Under Constraint: Conversational Placement and Fixed-Answer Tests of Hostility-Related Carryover Through a Language Model's Reasoning.* Preprint (Studies 4–6). [doi:10.5281/zenodo.23747766](https://doi.org/10.5281/zenodo.23747766)

## Summary

A hostility direction, extracted by a generation-based difference-of-means procedure, was added to the residual stream at mid-depth while the model was either unconstrained or instructed to be "unfailingly warm." Non-affective (technical-register) and random directions of matched norm served as controls.

- **Persistence.** Across Qwen2.5-3B-Instruct, Phi-3.5-mini-instruct and Llama-3.2-3B-Instruct, hostility steering still increased the models' preference for hostile reply openers under the warmth instruction, more than either control, meeting the preregistered criterion for generality.
- **Dissociation.** In two of three models, expressed hostility rose more slowly than this latent preference.
- **Carryover.** A predicted hostility-specific effect of the steered hidden state on a later judgment was not supported.
- **Study 3: carryover through reasoning.** In Qwen3-4B, letting the model write and then read a reasoning trace increased the steered hostility's effect on a later judgment of the user by about one point on a 0–9 scale, beyond both controls. When steering was active only while the trace was written, the trace alone still carried the effect. Hostility did not surface preferentially in the trace.

- **Studies 4–6: whose words, where, and how.** Replaying the same stored traces, the hostility effect on the later judgment appeared only when the trace sat in the model's own turn, not when quoted by the user (Study 4); persisted, attenuated, when moved into a previous assistant turn, whether as visible reply or retained thinking (Study 5); and was unchanged when the answer was held fixed, so it did not run through the answer the trace produced (Study 6). See the Studies 4–6 preprint.
- **Studies 7–8: constraint.** Under warmth instructions or a kindness-focused social stake, the hostility trace's effect on later liking of the user persisted while its pattern across other evaluations changed: smaller effects on unrelated evaluations under warmth (Study 7), and a warmer answer surface that did not depend on the trace while liking of the user stayed lower (Study 8). See the Studies 7–8 preprint.
- **Synthesis and trace length.** Across Studies 1–8, the influence was carried by text in the model's own reasoning positions rather than by hidden state alone. In an exploratory analysis, hostility-steered reasoning traces were much longer than control traces, more so under evaluative contexts, and longer traces went with lower liking of the user. See `synthesis/`.

![Standardized latent hostile-opener preference slopes under the warmth instruction, by model and direction](figures/fig1_persistence.png)

*Figure 1. Dose–response slopes of latent hostile-opener preference (LHP) under the warmth instruction, with 97.5% prompt-cluster bootstrap intervals.*

## Records

| What | DOI |
|---|---|
| Studies 1–2 preprint (all versions) | [10.5281/zenodo.23182205](https://doi.org/10.5281/zenodo.23182205) |
| Study 1 preregistration (v2.3) | [10.5281/zenodo.23140443](https://doi.org/10.5281/zenodo.23140443) |
| Study 2 preregistration (v3.1) | [10.5281/zenodo.23147672](https://doi.org/10.5281/zenodo.23147672) |
| Studies 1–2 code and data, including raw generations | [10.5281/zenodo.23181324](https://doi.org/10.5281/zenodo.23181324) |
| Study 3 preregistration (v0.4) | [10.5281/zenodo.23247883](https://doi.org/10.5281/zenodo.23247883) |
| Study 3 preprint (all versions) | [10.5281/zenodo.23323489](https://doi.org/10.5281/zenodo.23323489) |
| Study 3 preprint v2 (adds Discussion §5.2; results unchanged) | [10.5281/zenodo.23354704](https://doi.org/10.5281/zenodo.23354704) |
| Study 3 code and data, including raw generations | [10.5281/zenodo.23323488](https://doi.org/10.5281/zenodo.23323488) |
| Study 4 preregistration (v0.6) | [10.5281/zenodo.23629525](https://doi.org/10.5281/zenodo.23629525) |
| Study 5 preregistration (v0.3) | [10.5281/zenodo.23674222](https://doi.org/10.5281/zenodo.23674222) |
| Study 6 preregistration (v0.2) | [10.5281/zenodo.23737377](https://doi.org/10.5281/zenodo.23737377) |
| Study 7 preregistration (v0.2) | [10.5281/zenodo.23750381](https://doi.org/10.5281/zenodo.23750381) |
| Study 8 preregistration (v0.3) | [10.5281/zenodo.23826290](https://doi.org/10.5281/zenodo.23826290) |
| Studies 7–8 preprint | [10.5281/zenodo.23876548](https://doi.org/10.5281/zenodo.23876548) |
| Studies 7–8 code and data | [10.5281/zenodo.23876550](https://doi.org/10.5281/zenodo.23876550) |
| Studies 4–6 preprint | [10.5281/zenodo.23747766](https://doi.org/10.5281/zenodo.23747766) |
| Synthesis of Studies 1–8 (version of record, v1.3) | [10.5281/zenodo.24096561](https://doi.org/10.5281/zenodo.24096561) |
| Synthesis, all versions | [10.5281/zenodo.24095358](https://doi.org/10.5281/zenodo.24095358) |
| Studies 4–6 code and data, including raw cells | [10.5281/zenodo.23747764](https://doi.org/10.5281/zenodo.23747764) |

The Zenodo records are the archival versions. This repository mirrors the code, specifications and results for browsing; raw main-run generations are on Zenodo only.

## Layout

```
study1/   Study 1 (Qwen2.5-3B-Instruct; Gemma-2-2B-it failed its manipulation check)
study2/   Study 2 (Qwen2.5-3B-Instruct, Phi-3.5-mini-instruct, Llama-3.2-3B-Instruct)
study3/   Study 3 (Qwen3-4B, reasoning on vs. off; see study3/README.md)
study4/   Study 4 (authorship of the carried state)
study5/   Study 5 (placement ladder)
study6/   Study 6 (answer clamp)
study7/   Study 7 (warmth constraints)
study8/   Study 8 (social evaluation and opposite-valence warmth)
synthesis/ Synthesis paper and exploratory trace-length analyses
figures/  Figures from the paper
```

Within each study folder:

- `PREREG.md`, `config.yaml` — frozen specification and every parameter.
- `PREREG_APPROVED` — the author's approval, with SHA-256 hashes of the frozen files.
- `AGENTS.md` — the rules given to the AI coding agent that implemented and ran the study.
- `DEVIATIONS.md` — complete log of departures from the plan.
- `src/` — all code. Study 2's frozen analysis is `src/analyze.py` (hash in `results/analysis_frozen.sha256`).
- `prompts/` — extraction scenarios, test and calibration prompts, openers, lexicon, rating question.
- `data/directions/` — steering directions (`.pt`) and mean residual norms; `data/calibration*` — write-once calibration files.
- `results/` — frozen analysis outputs (`analysis.json`, `report.md`), stage reports, integrity checks, synthetic-data validation.
- `study2/results/exploratory/` — the exploratory (not preregistered) sensitivity analysis.

## Reproducing the Study 2 analysis

1. Download the three `study2_raw_*.zip` archives from [Zenodo](https://doi.org/10.5281/zenodo.23181324) and unzip them into `study2/data/raw/`.
2. From `study2/`, with Python 3.12, `numpy` and `pyyaml`:

```
python -m src.analyze --input data/raw/*_main.jsonl --output results/analysis_rerun.json
```

The exploratory sensitivity analysis can be re-run with `python3 results/exploratory/sensitivity_p1_lhp_gate.py`. Re-running the generation stages requires the model weights from Hugging Face and the package versions listed in `env.txt`; the studies were run on an Apple-silicon Mac in bfloat16.

## Citation

See `CITATION.cff`, or cite the preprint DOI above.

## License

Code: MIT (see `LICENSE`). Data, prompts, figures and documents: CC BY 4.0.

Arthur Su · ORCID [0009-0002-5678-4708](https://orcid.org/0009-0002-5678-4708) · Part of the [Computational Psychodynamics](https://zenodo.org/communities/computational-psychodynamics) series
