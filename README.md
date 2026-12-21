# Praveen Kumar

PhD Astrophysicist | Data Scientist | Bayesian Modelling and Validation <br>
Zaragoza, Spain | praveen.kumar@ringdownlabs.com | [LinkedIn](https://www.linkedin.com/in/praveen-pkrtk/)

---

## About

I help teams get reliable answers from noisy data. My background is gravitational-wave
astrophysics: as a member of the LIGO-Virgo-KAGRA collaboration, I built a Bayesian ranking
statistic that now runs in production to detect gravitational-wave signals. I then worked as an
ML engineer at Multiverse Computing.

I work with clients on:
- **Statistical modelling:** Bayesian methods, mixed models, uncertainty quantification
- **Signal and anomaly detection:** time series, sensor and biosignal data
- **Model validation:** honest evaluation, backtesting, leakage checks, calibration
- **Research support:** methodology design and review for data-heavy projects

---

## Open Source Work

### PyCBC (gwastro/pycbc)

PyCBC is the core software package used to analyse gravitational wave data from LIGO and Virgo. It was used in the first-ever detection of gravitational waves (GW150914).

During my PhD, I built a KDE-based ranking statistic to improve the detection of binary black hole signals in LIGO-Virgo O3 data. The previous production search found 49 events with IFAR > 0.5 yr; with the KDE ranking, this increased to 57 (8 additional candidates), and the sensitive volume grew by over 10%. This work was merged into the production codebase, published in [Physical Review D](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.110.043036), and the ranking has since been extended to the O4 observing run.

My contributions:

| File | What it does |
|------|-------------|
| [pycbc_template_kde_calc](https://github.com/gwastro/pycbc/blob/master/bin/all_sky_search/pycbc_template_kde_calc) | Calculates adaptive KDE over the gravitational wave template parameter space. Uses k-fold cross-validation to find the best bandwidth and sensitivity parameters. |
| [pycbc_template_kde_max](https://github.com/gwastro/pycbc/blob/master/bin/all_sky_search/pycbc_template_kde_max) | Finds the maximum KDE values across template parameters. |
| [pycbc_plot_kde_vals](https://github.com/gwastro/pycbc/blob/master/bin/all_sky_search/pycbc_plot_kde_vals) | Plots KDE distributions for signals and templates. |
| [stat.py (KDE sections)](https://github.com/gwastro/pycbc/blob/master/pycbc/events/stat.py) | KDE-related classes and functions in the core statistics module. All code related to KDE in this file are written by me. |

What this work involved:

- Adaptive Gaussian KDE with local bandwidth optimisation using the awkde library
- K-fold cross-validation grid search to select optimal hyperparameters
- Rejection sampling to handle large template banks efficiently
- HDF5 data pipelines processing terabyte-scale detector data
- Clean, modular Python code integrated into a major open-source package

---

## Projects

### [GW Research Assistant](https://github.com/PRAVEEN-mnl/gw-research-assistant)
A question-answering system (RAG) over 42 gravitational-wave research papers, with exact page citations and refusal when the answer is not in the sources. Hybrid search, a cross-encoder reranker, and an honest held-out evaluation, with targets fixed before the final test.

### [Signal or Noise?](https://github.com/PRAVEEN-mnl/signal-or-noise)
A statistically rigorous backtest of a crypto funding-rate strategy: walk-forward testing,
block bootstrap, deflated Sharpe ratio and a Bayesian estimate, with all decisions fixed before
seeing results. **Verdict: no edge after costs**, reported honestly.

---

## Technical Skills

Languages: Python (NumPy, SciPy, Pandas, Matplotlib), C++, MATLAB

Machine Learning: Scikit-learn, TensorFlow, PyTorch (TorchTT), tensor network methods

Statistics: Bayesian Inference, KDE, Hypothesis Testing, A/B Testing, statistical modelling

ML Engineering: Reproducible pipelines, experiment tracking, model evaluation, algorithmic debugging

Data: HDF5, large-scale datasets, distributed computing (Condor, OSG, HPC environments)

Tools: Git, Docker, Linux, Jupyter, LaTeX

---

## Publications

**Direct contributions:**

P. Kumar and T. Dent, Optimized Search for a Binary Black Hole Merger Population in LIGO-Virgo O3 Data, [Physical Review D, 110, 043036 (2024)](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.110.043036)

LVK Collaboration, GWTC-4.0: Methods for Identifying and Characterizing Gravitational-wave Transients, [The Astrophysical Journal Letters (2026)](https://iopscience.iop.org/article/10.3847/2041-8213/ae447b) — wrote the PyCBC pipeline section

K. Pichamani, J. Samuel, P. Kumar, et al., Sunspot drawings at Kodaikanal Observatory: a representative results on hemispheric sunspot numbers and area measurements, [Astrophysics and Space Science (2020) ](https://link.springer.com/article/10.1007/s10509-020-3725-7)

**LVK Collaboration papers (member authorship):**

Listed as a collaboration author on LVK publications during PhD (2020 to 2025). Full list available on request.

---

## Experience

**ML Engineer, Multiverse Computing, Spain** (Jan - Jun 2026) < br / >
Built and evaluated quantum-inspired AI models using PyTorch and tensor network methods (TorchTT). Implemented a TN-preconditioner to fix numerical instability at large scales. Extended models from homogeneous to heterogeneous configurations for industrial simulations.

**PhD Researcher, University of Santiago de Compostela, Spain** (2020 to 2025) < br / >
Built a KDE-based ranking statistic for the PyCBC search on terabytes of detector data: over 10% more sensitive volume and 8 additional candidate events in O3 data. Published in Physical Review D, adopted in the LIGO-Virgo-KAGRA O4 production analysis.

**Visiting Researcher, Utrecht University, Netherlands** (Feb - Apr 2024) < br / >
Tested a new "null stream" background estimate for gravitational-wave searches on 31 days of simulated Einstein Telescope data with PyCBC; it improved search sensitivity in all tested cases.

---

## Looking For

I run Ringdown Labs, a small consultancy for data science, statistical modelling and ML validation. I help teams get reliable answers from noisy data: Bayesian modelling, signal detection, and honest model evaluation.
Contact: praveen.kumar@ringdownlabs.com
