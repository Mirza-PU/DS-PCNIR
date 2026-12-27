# DS-PCNIR

**Dual-Scale Physics-Constrained Neural Implicit Reconstruction** for sparse, shift-invariant Fourier closure-quantity inversion, evaluated on the EHT 2017-097 Stokes I benchmark.

DS-PCNIR combines parallel local and global Fourier feature branches with gated Dual-Scale Cross-Consistency Blocks (DSCCB) and in-loop visibility-residual feedback. It decodes nonnegative, flux-conserving images across continuous resolutions ($32\times 32$, $64\times 64$, and $128\times 128$) under strict total-flux conservation ($2.163\,\mathrm{Jy}$).

This repository focuses on computational inverse-problem methodology and diagnostic auditing—testing architectural ablations, a discrete $64\times 64$ baseline, a no-hole control ($\lambda_{\mathrm{hole}} = 0$), and a $44\,\mu\mathrm{as}$ synthetic crescent stress test—rather than claiming new astrophysical discoveries about Sagittarius A*.

## Key Results

Evaluated on the EHT 2017-097 best-time Stokes I dataset (6,419 closure-phase triangles and 4,921 log closure-amplitude quadrangles) across five random seeds (42–46):

* **Full model (Variant A):** $\chi^2_{\mathrm{CP}} = 1.325 \pm 0.005$, $\chi^2_{\mathrm{CA}} = 0.628 \pm 0.035$, $15\,\mu\mathrm{as}$ beam-convolved shadow contrast $0.792 \pm 0.031$.
* **Discrete $64\times 64$ baseline:** $\chi^2_{\mathrm{CP}} = 1.313$, $\chi^2_{\mathrm{CA}} = 0.561$, contrast $0.020$.
* **Local-only ablation (Variant D):** Contrast collapses to $0.097 \pm 0.093$.
* **No-hole control ($\lambda_{\mathrm{hole}} = 0$):** Contrast drops to $-1.208$, showing that central shadow centering is prior-enforced rather than blindly discovered from closure data alone.
* **Synthetic crescent stress test ($44\,\mu\mathrm{as}$):** Documents prior-scale mismatch when fixed $25\,\mu\mathrm{as}$ ring and $12\,\mu\mathrm{as}$ hole priors disagree with the injected morphology.

## Repository Contents

The experimental archive (`dspcnir_q1_pack.zip`) contains:

* Core DS-PCNIR implementation (dual-scale Fourier feature branches, DSCCB gating, visibility-residual feedback).
* Multi-seed ablation scripts and logs for Variants A–E (seeds 42–46).
* Discrete $64\times 64$ closure baseline, no-hole control, and $44\,\mu\mathrm{as}$ synthetic crescent stress tests.
* Generated PNG figures and summary tables used in the manuscript.

## Requirements

* Python 3.9+
* PyTorch (CUDA recommended)
* NumPy, SciPy, Matplotlib

```bash
pip install torch numpy scipy matplotlib
