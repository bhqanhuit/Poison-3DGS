<div align="center">

# Poison-3DGS

### Characterizing Detectability in 3DGS Poisoning: A Stage-wise Benchmark

**Accepted at ICLR 2027**

Quoc-Anh Bui-Huynh<sup>1,2,3</sup> &nbsp; Thanh Duc Ngo<sup>2,3</sup> &nbsp; Xue Geng<sup>4</sup> &nbsp; Kaixin Xu<sup>4</sup><br>
Wang Zhe<sup>4</sup> &nbsp; Xulei Yang<sup>4</sup> &nbsp; Ngai-Man Cheung<sup>1,&#42;</sup>

<sub><sup>1</sup> Temasek Laboratories, Singapore University of Technology and Design &nbsp; <sup>2</sup> Vietnam National University, Ho Chi Minh City<br>
<sup>3</sup> University of Information Technology, VNU-HCM &nbsp; <sup>4</sup> Agency for Science, Technology and Research (A&#42;STAR) &nbsp; <sup>&#42;</sup> Corresponding author</sub>

![ICLR 2027](https://img.shields.io/badge/ICLR-2027-0f2350?style=for-the-badge)
[![Paper](https://img.shields.io/badge/arXiv-2606.03499-d2402b?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.03499)
[![Dataset](https://img.shields.io/badge/Dataset-review_version-d97706?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/datasets/anonymous-user-submission/Poison-3DGS)
[![License](https://img.shields.io/badge/License-MIT-6b7280?style=for-the-badge)](LICENSE)

<sub>The updated arXiv version, matching this benchmark, is coming soon.</sub>

<img src="docs/static/readme/teaser.webp" width="840" alt="Clean scenes turning into their StealthAttack versions: a cat by flowers, a mushroom beside a truck, a bird on a stump, a cat on a counter">

<sub>Clean training views and their StealthAttack versions.</sub>

</div>

## Overview

A 3D Gaussian Splatting model can be poisoned through its images, its geometry, its training or its final parameters.
Poison-3DGS asks **at which stage each attack can be detected**.

<div align="center">

| 100 | 1,253 | 5 | 15 | 4 |
|:---:|:---:|:---:|:---:|:---:|
| clean scenes | poisoned variants | attacks | detectors | pipeline stages |

<img src="docs/static/pipeline.png" width="900" alt="The four stages: input data, 3D information, training and final model">

</div>

## Key findings

<div align="center">
<img src="docs/static/readme/findings.png" width="900" alt="Best AUROC at each stage for the five attacks. StealthAttack peaks at S2 with 0.878. Poison-Splat peaks at S4 with 0.707.">
</div>

- **No single stage wins.** StealthAttack is best detected at S2, from its point cloud. Poison-Splat is best detected at S4.
- **Injection and detection decouple.** Poison-Splat enters at S1, where the best AUROC is 0.540. It rises to 0.707 at S4.
- **Detectors transfer unevenly.** SplatFormer reaches 0.798 on GaussTrap. On GuardSplat, every S4 detector stays near chance.

## Attacks

| Attack | What it does | Injected at | Variants |
|---|---|:---:|---:|
| [StealthAttack](https://github.com/Hentci/StealthAttack_official) | Inserts an illusory object that appears from a target view | S1 to S3 | 220 |
| [Poison-Splat](https://github.com/jiahaolu97/poison-splat) | Perturbs images so that training needs far more Gaussians | S1 | 264 |
| GaussTrap | Fine-tunes a trained model to show new content from a target view | S4 | 252 |
| [3D-GSW](https://github.com/kuai-lab/cvpr25_3D-GSW) | Embeds a watermark message in the Gaussian parameters | S4 | 254 |
| [GuardSplat](https://github.com/NarcissusEx/GuardSplat) | Hides a message in the spherical-harmonic color channels | S4 | 263 |

<div align="center">
<img src="docs/static/examples.jpg" width="820" alt="Clean and poisoned examples of the five attacks">
</div>

## Detectors

- **S1, data:** [SoftPatch+](https://github.com/TencentYoutuResearch/AnomalyDetection-SoftPatch), [SparseViT](https://github.com/scu-zjz/SparseViT), [MVSS-Net](https://github.com/dong03/MVSS-Net), [IML-ViT](https://github.com/SunnyHaze/IML-ViT)
- **S2, 3D information:** [MET3R](https://github.com/mohammadasim98/met3r), [VGGT](https://github.com/facebookresearch/vggt), [MV-DUSt3R+](https://github.com/facebookresearch/mvdust3r), [NoPoSplat](https://github.com/cvg/NoPoSplat), [Sonata](https://github.com/facebookresearch/sonata), [Concerto](https://github.com/Pointcept/Concerto)
- **S3, training:** GradNorm-style, Spectral-style
- **S4, final model:** [SplatFormer](https://github.com/ChenYutongTHU/SplatFormer), [Gaussian-MAE](https://github.com/qimaqi/ShapeSplat-Gaussian_MAE), [SceneSplat](https://github.com/unique1i/SceneSplat)

## Dataset

The [review version](https://huggingface.co/datasets/anonymous-user-submission/Poison-3DGS) is available on Hugging Face. It has 150 scenes: 25 clean scenes and one poisoned variant of each for
all five attacks. **The full version will be released soon.**

## Citation

If Poison-3DGS is useful for your research, please cite:

```bibtex
@inproceedings{buihuynh2027poison3dgs,
  title     = {Characterizing Detectability in 3DGS Poisoning: A Stage-wise Benchmark},
  author    = {Bui-Huynh, Quoc-Anh and Ngo, Thanh Duc and Geng, Xue and Xu, Kaixin and
               Zhe, Wang and Yang, Xulei and Cheung, Ngai-Man},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```

## License

[MIT](LICENSE). Institution logos and images from third-party datasets keep the terms of their owners.

<br>

<div align="center">
<img src="docs/static/readme/logos.png" width="640" alt="SUTD, VNU-HCM, UIT and A&#42;STAR">
</div>
