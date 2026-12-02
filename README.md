<h1><img src="https://cmlab-korea.github.io/OTTER/otter-mascot.webp" width="32" alt="OTTER logo"> OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation</h1>

**[Seungho Choi](https://oh-gnues-iohc.github.io/)**<sup>1,2</sup>, **[Sanglim Han](https://gma.cau.ac.kr/)**<sup>1</sup>, **[Victoria Vesna](https://dma.ucla.edu/people/victoria-vesna)**<sup>3</sup>, **[Jihyong Oh](https://cmlab-korea.github.io/)**<sup>1,2,†</sup>
<br>
<sup>1</sup> Chung-Ang University · <sup>2</sup> Creative Vision and Multimedia Lab (CMLab) · <sup>3</sup> University of California, Los Angeles
<br>
<sup>†</sup> Corresponding author

[![Project Page](https://img.shields.io/badge/Project-Page-1E90FF)](https://cmlab-korea.github.io/OTTER/)
[![arXiv](https://img.shields.io/badge/arXiv-2611.40957-b31b1b)](https://arxiv.org/abs/2611.40957)
[![Stars](https://img.shields.io/github/stars/CMLab-Korea/arXiv-OTTER?style=social)](https://github.com/CMLab-Korea/arXiv-OTTER/stargazers)

---

This is the official repository for **OTTER**. The implementation is not yet public.

## News

- The [arXiv preprint](https://arxiv.org/abs/2611.40957) and [project page](https://cmlab-korea.github.io/OTTER/) are available.

<details>
<summary><b>Abstract</b></summary>

OTTER restores fine detail in one step. It uses recurring structures within each aligned training pair to estimate score supervision without a teacher model or auxiliary score network. The method applies to real-world super-resolution and all-in-one image restoration.

</details>

<details>
<summary><b>Method Overview</b></summary>

Nonparametric Score Distillation finds recurring local structures in the reference and compares input-relative residuals at the selected locations. The resulting drift supervises high-frequency detail, while paired reconstruction preserves fidelity.

</details>

---

## Code Release

**Code is coming soon.** Star or watch this repository to follow the release.

## Results

- [Interactive comparisons](https://cmlab-korea.github.io/OTTER/#results) for real-world super-resolution and all-in-one restoration.
- [Method animation](https://cmlab-korea.github.io/OTTER/#method) showing how one image pair supplies multiple samples.
- [Supplementary Fig. S1](https://cmlab-korea.github.io/OTTER/#fig-s1) with additional super-resolution comparisons.

---

## Citation

```bibtex
@misc{choi2026otter,
  title = {{OTTER}: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation},
  author = {Choi, Seungho and Han, Sanglim and Vesna, Victoria and Oh, Jihyong},
  year = {2026},
  eprint = {2611.40957},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2611.40957}
}
```

---

## Star History

<a href="https://www.star-history.com/?repos=CMLab-Korea%2FarXiv-OTTER&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=CMLab-Korea/arXiv-OTTER&amp;type=date&amp;theme=dark">
    <img alt="Star History chart for OTTER" src="https://api.star-history.com/chart?repos=CMLab-Korea/arXiv-OTTER&amp;type=date">
  </picture>
</a>
