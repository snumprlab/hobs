# What Limits Few-Step Diffusion Bridge Sampling? 
(Accepted at AAAI 2027, Main Technical Track)

[![AAAI 2027](https://img.shields.io/badge/AAAI-2027-blue)](https://aaai.org/conference/aaai/aaai-27/)
[![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8c1b13)](https://openreview.net/forum?id=w590UPtWw8)
[![arXiv](https://img.shields.io/badge/arXiv-2612.27924-b31b1b)](https://arxiv.org/abs/2612.27924)

**What Limits Few-Step Diffusion Bridge Sampling?**<br>
> [Sankarshana Venugopal](mailto:sankarshana.v@gmail.com), [Mohammad Mostafavi](mailto:mostafavi.isfahani@gmail.com), [Jonghyun Choi](mailto:jonghyunchoi@snu.ac.kr)  
> Seoul National University  

<p align="center">
  <img src="images/teaser.png" width="60%"><br>
  <em><b>Performance–budget frontier.</b> At 8 NFEs, HOBS-3 improves on both the second-order single-step (DBMSolver) and the third-order multistep (DBIM-3) baselines.</em>
</p>

## Abstract

Training-free samplers for diffusion bridge models differ in the coordinate in which the denoiser is integrated and where along each step it is evaluated. Why one choice succeeds where another fails has not been fully understood. We analyze these samplers as approximations to one weighted integral of the denoiser per step, whose weighted measure is determined by the bridge dynamics and prediction parametrization. The coordinate, the interpolation basis, and the evaluation nodes remain free. This lets us examine each choice separately. In DBMSolver's log-SNR coordinate, the quadratic integration moment has no elementary closed form but can be computed numerically. In DBIM's coordinate $\log u$, every polynomial moment is elementary and follows from a one-step recurrence. For the constant-mixing parametrizations considered, the weight density is monotone in $u$, and $x_0$-prediction places 78% of its mass where the denoiser shows under 9% of its variation. Node placement has a particularly large effect. With the basis and moments held fixed, moving the evaluation nodes increases FID by 40% to 311%. These results give High-Order Bridge Samplers (HOBS), which use a single configuration across benchmarks. At 8 NFE, HOBS-3 reduces FID by 6.7% to 47.4% relative to the stronger of DBIM-3 and DBMSolver on each of four benchmarks. HOBS-3 also achieves lower FID than our extension of DBMSolver with numerically computed moments on all four benchmarks.

## Highlights

- **One framework:** DBIM, DBMSolver, and HOBS expressed as choices of coordinate, basis, and nodes within one weighted denoiser integral.
- **Elementary coefficients at any order:** a simple recurrence for the polynomial moments in the $\log u$ coordinate, so no special functions are needed.
- **Node placement matters most:** in-step evaluation nodes are the largest lever on few-step quality.
- **Training-free:** HOBS works directly on pretrained DDBM checkpoints, with no fine-tuning or distillation.

## Results (8 NFEs, FID ↓, mean over 3 seeds)

| Sampler | Edges2Handbags | DIODE | Face2Comics | CelebAMask-HQ |
|---|---|---|---|---|
| DBMSolver | 0.859 | 2.380 | 1.892 | 41.386 |
| DBMSolver-3 | 0.630 | 2.343 | 1.362 | 39.675 |
| **HOBS-3 (ours)** | **0.617** | **2.229** | **1.006** | **38.055** |

All samplers use identical checkpoints, the same Karras schedule and 8 NFEs (seeds 0, 42 and 2809). DBMSolver-3 extends DBMSolver to three evaluations per step, with its non-elementary log-SNR coefficients computed numerically. HOBS-k uses k fresh denoiser evaluations per interior step, so a run of N time steps costs NFE = 2 + k(N − 2).

## Code

🚧 **Code coming soon.** This repository is the official reference for the paper. The sampler code will be released here, built on our [DBMSolver](https://github.com/snumprlab/dbmsolver) codebase (itself based on [DDBM](https://github.com/alexzhou907/DDBM) and [DBIM](https://github.com/thu-ml/DiffusionBridge)).

- [ ] HOBS sampler code (HOBS-3 / HOBS-4)
- [ ] Docker environment
- [ ] Sampling and evaluation scripts for Edges2Handbags, DIODE, Face2Comics, and CelebAMask-HQ

## Related Work from Our Group

- [DBMSolver: A Training-free Diffusion Bridge Sampler for High-Quality Image-to-Image Translation](https://github.com/snumprlab/dbmsolver) (CVPR 2026).

## Acknowledgement

This work was supported by the InnoCORE program of the Ministry of Science and ICT ( 26-InnoCORE-01 ).
본 연구는 과학기술정보통신부에서 지원하는 과학기술원 InnoCORE 사업에 의해 수행되었습니다.(26-InnoCORE-01).

## Citation

If you find our work useful for your research, please consider citing our paper:

```bibtex
@InProceedings{venugopal2027hobs,
    author    = {Venugopal, Sankarshana and Mostafavi, Mohammad and Choi, Jonghyun},
    title     = {What Limits Few-Step Diffusion Bridge Sampling?},
    booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
    year      = {2027}
}
```
