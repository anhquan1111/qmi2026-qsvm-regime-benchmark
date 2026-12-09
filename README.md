# Regime-dependent performance of a four-qubit quantum kernel SVM

Code, protocol files, per-run results and audit scripts for the manuscript

> Nang Hung Van Nguyen, Quan Tran Anh Vo, Phuc Hao Do, Quang Anh Nguyen, Minh Tuan Pham.
> *Regime-dependent performance of a four-qubit quantum kernel support vector
> machine for network intrusion detection: an empirical benchmark on NSL-KDD
> and UNSW-NB15.* Submitted to Quantum Machine Intelligence.

Every figure, table and number in the manuscript is computed from the files
in this repository. The quantum kernel is simulated exactly (statevector);
no quantum hardware and no GPU is needed.

## Contents

```
config.py, configs/   paths and the frozen protocol (seeds, N grid, nesting rule)
src/c4_pipeline.py    quantum kernel, representation, sampling protocol, statistics
runners/              experiments, analyses, figure and table scripts, audits
notebooks/            the notebooks that produced the C1-C3 results, and preprocessing
results/              per-run results behind every reported number
data/                 preprocessed NSL-KDD and UNSW-NB15 records
models/               fitted feature selector, PCA and angle scaler (C1)
paper/paper1_qmi/     the figures and generated tables as they appear in the manuscript
```

## Reproducing the figures and tables

```bash
pip install -r requirements.txt

python runners/make_paper1_figures.py   # Figures 4-12
python runners/make_ref_arm_table.py    # reference-arm number macros
python runners/make_qmi_tables.py       # the generated LaTeX tables
```

Tested with Python 3.12 and the versions pinned in `requirements.txt`.

## The audits

Four scripts check the reported numbers against the per-run records:

```bash
python runners/audit_c4.py        # 100 statistics, recomputed independently of the pipeline
python runners/audit_figures.py   # the 36 plotted quantities
python runners/verify_lemma1.py   # the kernel expansion of Lemma 1 against the exact kernel (15 checks)
python runners/verify_noise10.py  # the ten-run noise check (40 checks)
```

`audit_figures.py` also checks that every figure file is newer than its
script and data. Right after a `git clone` the file times are those of the
checkout, so it reports these checks as SKIP rather than PASS or FAIL.

## Re-running the experiments

The sweeps (`runners/run_*.py`) recompute quantum Gram matrices and take
hours on a CPU. Each run checks that the fast statevector kernel agrees with
the Qiskit fidelity kernel to 1e-9 on 150 random inputs before it measures
anything. Kernel caches are not included; they are rebuilt on first run.

The training split of NSL-KDD is stored compressed
(`data/nslkdd/processed_data/NSL_KDD_Train_Cleaned.csv.gz`); the pipeline
reads it directly. The notebooks open the plain CSV, so run
`gunzip -k data/nslkdd/processed_data/NSL_KDD_Train_Cleaned.csv.gz` first.
Per-record prediction files of the C3 shift experiments are not included;
`notebooks/nslkdd/C3_revision.ipynb` regenerates them.

## Data

Both datasets are public. This repository redistributes only preprocessed
records (cleaned and one-hot encoded) derived from them.

**NSL-KDD**, Canadian Institute for Cybersecurity, University of New
Brunswick (<https://www.unb.ca/cic/datasets/nsl.html>). The dataset page
allows redistribution in any form, provided that any use or redistribution
cites the dataset and the paper:

> M. Tavallaee, E. Bagheri, W. Lu, and A. A. Ghorbani, "A detailed analysis
> of the KDD CUP 99 data set," in *Proc. IEEE Symposium on Computational
> Intelligence for Security and Defense Applications (CISDA)*, 2009.

**UNSW-NB15**, N. Moustafa and J. Slay, UNSW Canberra
(<https://research.unsw.edu.au/projects/unsw-nb15-dataset>). Free use is
granted for academic research; commercial use must be agreed with the
authors, who hold the copyright. The dataset page asks users to cite five
papers listed there, the first of which is:

> N. Moustafa and J. Slay, "UNSW-NB15: a comprehensive data set for network
> intrusion detection systems (UNSW-NB15 network data set)," in *Military
> Communications and Information Systems Conference (MilCIS)*, IEEE, 2015.

## Notes

Comments inside the scripts and notebooks are partly in Vietnamese. The code
(names, functions, outputs) is in English.

## License

Code: MIT (see `LICENSE`). NSL-KDD and UNSW-NB15 remain under their original
terms, given above.
