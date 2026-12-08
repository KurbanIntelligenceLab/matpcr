# Physics as the Label for Measuring and Correcting Materials Reasoning in Multimodal Models

<p>
  <a href="https://www.hasankurban.com/">Hasan Kurban</a>,
    <a href="https://rasulkhanbayov.github.io/">Rasul Khanbayov</a>,
  <a href="https://www.linkedin.com/in/mustafa-kurban-9ba46480/">Mustafa Kurban</a>
</p>

<p><strong>Published in <a href="https://doi.org/10.1016/j.knosys.2026.117295"><em>Knowledge-Based Systems</em></a>, vol. 355 (2027)</strong></p>

<p>
  📄 <a href="https://doi.org/10.1016/j.knosys.2026.117295"><strong>Paper (KBS)</strong></a> ·
  📝 <a href="https://arxiv.org/abs/2609.12181"><strong>arXiv</strong></a> ·
  🤗 <a href="https://huggingface.co/rasulkhanbayov/matpcr-verifier"><strong>Verifier (Hugging Face)</strong></a> ·
  🗂️ <a href="https://doi.org/10.5281/zenodo.21829643"><strong>Data (Zenodo)</strong></a>
</p>

<img src="assets/overview.jpg" alt="MatPCR overview" width="60%">

This repository contains the code for **MatPCR**, a label-free benchmark that checks whether the physical quantities a model states while reasoning about materials data obey established physical constraints, together with the **Physical-Consistency Rate (PCR)** metric, **Constraint-Grounded Self-Verification (CGSV)**, and the training code for the open verifier.

## Abstract

Vision-language and language models increasingly interpret materials data, yet most benchmarks score final answers rather than whether the quantities a model states while reasoning obey established physical constraints. We introduce MatPCR, a label-free benchmark that uses six programmatic oracle families spanning diffraction geometry, microscopy scale, Raman peak structure, and Materials Project-grounded checks of near-hull stability, computed band-gap class, and net magnetization to test the physical admissibility of each checkable quantity a reasoning chain states, summarized as the Physical-Consistency Rate (PCR). The oracles are necessary-condition checks; their precision is audited by human review with interval estimates, and their recall on real responses is not assumed. Across nine models and 4,334 checkable records, overall PCR ranges from 0.556 to 0.778, and paired item-level tests separate only differences larger than about 0.07. Constraint-Grounded Self-Verification reduces oracle-detected violations in all four tested models; paired before-after scoring shows that it also raises answer correctness, but that most revisions which clear the oracle move to an admissible rather than an exact value. An open verifier reaches ROC AUC = 0.850 in distribution, varies strongly across constraint families, and does not transfer at a useful level to any held-out constraint family. An exact identity quantifies how oracle error displaces the reported PCR.

## Contents

- `matpcr_metrics.py` — the oracle implementations (Bragg/XRD, SEM scale bar, spectral peak,
  stability, metallicity, magnetism), the PCR metric, bootstrap CI, exact McNemar, ROC AUC,
  Cohen's kappa, Holm/BH correction, and a synthetic smoke test at the bottom of the file
  (`python3 matpcr_metrics.py` checks that the estimators recover planted values).
- `experiments/final_oracle.py` — applies the final stability rule (near-hull abstention band) to
  already-collected records. `MATPCR_STABILITY_RULE=original` reproduces the original rule
  reported in the Supplementary Information.
- `experiments/*.py` — every experiment and analysis script: item builders and prompts
  (`pilot.py`, `pilot_dft.py`), the Half-A/Half-B oracle-validity harnesses, the PCR sweep
  (`exp2_*`), accuracy versus consistency (`exp3_*`), CGSV and its controls (`exp4_*`, `exp7_*`),
  verifier training and evaluation (`exp5_*`, `exp6_*`, `exp8_*`), robustness and audit analyses
  (`exp9`–`exp18`), figures (`exp19`, `exp20`) and the analyses added to the revised manuscript
  (`exp21`–`exp41`). Each script's docstring gives its run command, inputs and the table or figure
  it produces.
- `matpcr_runbook.txt` — the experiment protocol in run order.
- `requirements-lock.txt` — exact package versions of the environment that produced the reported
  numbers (Python 3.10).

## Data and weights

- MatPCR items, model responses, oracle labels and reference values with provenance, on Zenodo
  (all versions: https://doi.org/10.5281/zenodo.21829643). **Both versions are needed:**
  - [v1.0](https://doi.org/10.5281/zenodo.21829644): the 37 original files (main PCR sweep, CGSV,
    accuracy, verifier and oracle fired-case results, first-annotator review exports, `mp_provenance.json`);
  - [v2.0 (camera-ready)](https://doi.org/10.5281/zenodo.24430524): the files added for the published
    version (`exp21`–`exp41`, `mp_reference_batch.jsonl`, `mp_polymorphs.json`, `human_review_R1.zip`,
    `analysis_logs_R1.zip`, …).
- The 13 verifier adapters (LoRA on `Qwen2.5-0.5B-Instruct`):
  https://huggingface.co/rasulkhanbayov/matpcr-verifier
- Raw third-party data (opXRD, NFFA-EUROPE, RRUFF, Materials Project) is not redistributed here;
  see the manuscript's Data availability section for the sources.

## Reproducing the reported numbers

**Environment.** `pip install -r requirements-lock.txt`. `pytesseract` also needs the `tesseract`
binary (for example `conda install -c conda-forge tesseract`).

**Placement.** Download **both** Zenodo versions ([v1.0](https://doi.org/10.5281/zenodo.21829644) and [v2.0](https://doi.org/10.5281/zenodo.24430524)), then:

- put every `*.json`, `*.jsonl` and review `*.txt` file into `experiments/`
  (the four `*_halfB_review_2026-08-06.txt`, `xrd.txt` and `sem.txt` go in the repository root);
- put `mp_reference_batch.jsonl`, `mp_polymorphs.json` and `mp_provenance.json` into
  `$MATPCR_DATA_ROOT/mp_data/`;
- unzip `human_review_R1.zip` into `KBS_revision_R1/` (giving `KBS_revision_R1/human_review/...`);
- unzip `analysis_logs_R1.zip` into `experiments/`.

Raw opXRD and RRUFF files go under `$MATPCR_DATA_ROOT/opxrd/` and `$MATPCR_DATA_ROOT/rruff/`.
Set `MATPCR_DATA_ROOT` before running anything that reads raw data.

**Analyses without API cost.** `exp21`–`exp28`, `exp34`, `exp36`–`exp38`, `exp40`, `exp41`, `exp9`
and `exp31_si_tables.py --out <file>` regenerate the corresponding tables from the files above.
`exp28` needs `--query` to recompute its second part (otherwise it reads the cached
`mp_polymorphs.json`). `exp29` and `exp30` make paid API calls; their outputs are in the Zenodo
record. Scripts that query models need an OpenRouter key (`OPENROUTER_API_KEY`), and
`mp_fetch_reference_data.py` / `exp28 --query` need a Materials Project key (`MP_API_KEY`).

## License

- **Code:** MIT, see [`LICENSE`](LICENSE).
- **Data** (Zenodo record): CC-BY-4.0.
- **Verifier adapters** (Hugging Face): MIT.

## Citation

```bibtex
@article{kurban2027matpcr,
  title={Physics as the label for measuring and correcting materials reasoning in multimodal models},
  author={Kurban, Hasan and Khanbayov, Rasul and Kurban, Mustafa},
  journal={Knowledge-Based Systems},
  volume={355},
  pages={117295},
  year={2027},
  publisher={Elsevier},
  doi={10.1016/j.knosys.2026.117295}
}
```
