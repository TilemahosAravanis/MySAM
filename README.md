<div align="center">

# MySAM
## Inverting Any Object Identity into the Prompt Space of SAM3

[**Tilemachos Aravanis**](https://cmp.felk.cvut.cz/~aravatil/) · [**Bill Psomas**](https://billpsomas.github.io/) · [**Giorgos Kordopatis-Zilos**](https://gkordo.github.io/) · [**Giorgos Tolias**](https://cmp.felk.cvut.cz/~toliageo/)

Visual Recognition Group, FEE, Czech Technical University in Prague

<p align="center">
  <img src="./teaser.png" alt="Teaser image" width="95%">
</p>

[![Project Page](https://img.shields.io/badge/-Project_Page-green.svg?colorA=333&logo=html5)](http://vrg.fel.cvut.cz/MySAM/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.01964-b31b1b.svg)](https://arxiv.org/abs/2612.01964)
[![Papers with Code: SOTA on COCO-20^i (one-shot, training-free)](https://paperswithcode.co/api/v1/papers/2612.01964/leaderboard-badge.svg?eval=51880&live=1)](https://paperswithcode.co/api/v1/papers/2612.01964/leaderboard-badge-link?eval=51880)

</div>

> [!NOTE]
> **Code will be available soon!**

Official implementation of **MySAM: Inverting Any Object Identity into the Prompt Space of SAM3.**

**TL;DR:** MySAM performs **personalized segmentation** with a **frozen** SAM3. Given a single reference image with a masked object, it segments every occurrence of that same object in a new image, and predicts nothing when the object is absent. MySAM inverts the masked reference into **24 prompt embeddings** in the input space of SAM3's text encoder, the only learned parameters; SAM3 itself is never updated, and there is no pre-training on labeled object identities. Inversion runs once per object, and each test image then needs a single forward pass. Augmented views of the reference alone do not teach the object apart from its look-alikes. The key is **hard but diverse negatives**, retrieved from 10M unlabeled web images and selected by trading off hardness against redundancy. The same recipe, with context-based negatives, also does semantic-level **in-context segmentation**.

---

## Results

### One-shot personalized segmentation

Mean over three seeds. **mIoU 0×**: positive test images only. **mAP 1× / 5×**: COCO-style mask AP with 1 or 5 distractors per positive test image. FoundYou<sup>†</sup>, the strongest competitor, is our re-implementation of FoundYou on SAM3 based on the authors' training code.

**mIoU 0×**

| Method | ILIAS | YCB-V | PerSeg | T-LESS | DF2 | PODS | RT | Avg. |
|---|---|---|---|---|---|---|---|---|
| FoundYou<sup>†</sup> | 84.1 | 59.8 | 97.0 | 20.0 | 81.4 | 88.3 | 61.7 | 70.3 |
| MySAM | 87.6 | 80.0 | 96.8 | 34.9 | 87.9 | 91.6 | 72.4 | 78.7 |
| MySAM + DINOv3 | **88.2** | **80.2** | **97.0** | **39.1** | **88.0** | **92.1** | **79.8** | **80.6** |

**mAP 1×**

| Method | ILIAS | YCB-V | PerSeg | T-LESS | DF2 | PODS | RT | Avg. |
|---|---|---|---|---|---|---|---|---|
| FoundYou<sup>†</sup> | 75.5 | 42.9 | 96.1 | 6.7 | 60.8 | 80.0 | 40.2 | 57.5 |
| MySAM | 78.6 | 64.1 | 92.2 | 29.1 | 66.9 | **84.1** | 63.9 | 68.4 |
| MySAM + DINOv3 | **79.0** | **65.0** | **96.4** | **36.7** | **67.6** | 84.0 | **72.3** | **71.6** |

**mAP 5×**

| Method | ILIAS | YCB-V | PerSeg | T-LESS | DF2 | PODS | RT | Avg. |
|---|---|---|---|---|---|---|---|---|
| FoundYou<sup>†</sup> | 74.9 | 39.7 | 93.1 | 6.1 | 59.7 | 78.9 | 39.4 | 56.0 |
| MySAM | 72.6 | 56.0 | 86.3 | 23.7 | 58.3 | 80.7 | 55.8 | 61.9 |
| MySAM + DINOv3 | **76.2** | **58.6** | **94.8** | **34.0** | **62.7** | **81.8** | **70.2** | **68.3** |

### One-shot in-context segmentation

mIoU on the INSID3 benchmarks. FoRIS<sup>†</sup>: our rerun.

| Method | LVIS | COCO | ISIC | X-Ray | SUIM | iSAID | Pascal | PACO | Avg. |
|---|---|---|---|---|---|---|---|---|---|
| INSID3 | 41.8 | 57.6 | 54.4 | 78.8 | 54.9 | 52.1 | 50.5 | 38.7 | 53.6 |
| FoRIS<sup>†</sup> | 43.4 | 60.8 | 62.2 | **87.6** | 59.2 | **53.4** | **55.1** | **42.9** | 58.1 |
| MySAM | **50.7** | **68.6** | **66.8** | **87.6** | **59.4** | 52.7 | 51.6 | 39.3 | **59.6** |

See the paper for the full comparison.

## Intended use

MySAM segments objects of a specific identity. Applied to humans, this amounts to person re-identification, which can enable the surveillance and tracking of individuals without their consent. We deliberately exclude this task from our work and evaluation, and we oppose any application of MySAM to the identification or tracking of people.

## Citation

If you find this repository useful, please cite:

```bibtex
@article{aravanis2026mysam,
  title={MySAM: Inverting Any Object Identity into the Prompt Space of SAM3},
  author={Aravanis, Tilemachos and Psomas, Bill and Kordopatis-Zilos, Giorgos and Tolias, Giorgos},
  journal={arXiv preprint arXiv:2612.01964},
  year={2026}
}
```

## Acknowledgements

### Code and models

This project builds upon the following open-source projects and pretrained models. We thank the authors for making their code and models publicly available.

- [SAM3](https://github.com/facebookresearch/sam3)
- [DINOv3](https://github.com/facebookresearch/dinov3)
- [INSID3](https://github.com/visinf/INSID3) (in-context segmentation benchmarks and protocol)
- [Retrieve and Segment](https://github.com/TilemahosAravanis/Retrieve-and-Segment)

We thank the authors of FoundYou, especially Gabriele Trivigno, for providing the FoundYou training code, and Naomi Kombol and Pavel Šuma for their valuable comments on the manuscript.

### Funding

This work was supported by:

- [Czech Technical University in Prague](https://www.cvut.cz/en), grant No. SGS26/074/OHK3/1T/13
- The EU [Horizon Europe](https://research-and-innovation.ec.europa.eu/funding/funding-opportunities/funding-programmes-and-open-calls/horizon-europe_en) programme, MSCA Postdoctoral Fellowships [RAVIOLI](https://cordis.europa.eu/project/id/101205297) (No. 101205297) and [LUSt](https://cordis.europa.eu/project/id/101154126) (No. 101154126)
- The [Czech Science Foundation (GAČR)](https://gacr.cz/en/), grant GA26-24228S

### Computational resources

We acknowledge [VSB – Technical University of Ostrava](https://www.vsb.cz/en) and [IT4Innovations National Supercomputing Center](https://www.it4i.cz/en), Czech Republic, for awarding this project (OPEN-37-29) access to the [LUMI supercomputer](https://www.lumi-supercomputer.eu/), owned by the [EuroHPC Joint Undertaking](https://eurohpc-ju.europa.eu/), hosted by [CSC](https://csc.fi/en/) (Finland) and the LUMI consortium, through the [Ministry of Education, Youth and Sports of the Czech Republic](https://msmt.gov.cz/) via the [e-INFRA CZ](https://www.e-infra.cz/en) project (ID: 90254).

We acknowledge the [EuroHPC Joint Undertaking](https://eurohpc-ju.europa.eu/) for awarding this project access to the EuroHPC supercomputer [LEONARDO](https://leonardo-supercomputer.cineca.eu/), hosted by [CINECA](https://www.cineca.it/en) (Italy) and the LEONARDO consortium through a EuroHPC Development Access call (project EHPC-DEV-2026D02-029).

We acknowledge the [EuroHPC Joint Undertaking](https://eurohpc-ju.europa.eu/) for awarding this project access to the LUMI-G partition of the EuroHPC supercomputer [LUMI](https://www.lumi-supercomputer.eu/), hosted by [CSC](https://csc.fi/en/) (Finland) and the LUMI consortium through a EuroHPC Development Access call (project EHPC-DEV-2026D11-041).

The access to the computational infrastructure of the OP VVV funded project CZ.02.1.01/0.0/0.0/16_019/0000765 [“Research Center for Informatics”](https://rci.cvut.cz/) is also gratefully acknowledged.
