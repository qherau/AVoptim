# Refining Ground Truth Poses in Autonomous Driving Datasets via Neural Rendering (AVoptim / MOISST++)

**IEEE Robotics and Automation Letters (RA-L 2026)**

Quentin Herau, Nathan Piasco, Moussab Bennehar, Luis Roldão, Dzmitry Tsishkou, Bingbing Liu, Cyrille Migniot, Pascal Vasseur, Cédric Demonceaux

[Project Page](https://qherau.github.io/AVoptim/) · [Pose Leaderboard](https://qherau.github.io/AVoptim/pose_benchmark.html) · [Paper (arXiv)](https://arxiv.org/abs/2504.15776) · [IEEE RA-L DOI](https://doi.org/10.1109/LRA.2026.3732898) · [**Calibration Code (`qherau/neural-calibration`)**](https://github.com/qherau/neural-calibration) · [**Pose Benchmark (`qherau/avoptim-benchmark`)**](https://github.com/qherau/avoptim-benchmark)

## Code & Benchmark

- **Calibration & trajectory refinement (`MOISST++`):** Open-source Nerfstudio/PyTorch implementation in **[`qherau/neural-calibration`](https://github.com/qherau/neural-calibration)**.
- **Pose evaluation benchmark (`AVoptim`):** Open-source 10-metric evaluation suite (Nerfacto, Splatfacto, COLMAP SfM, and geometric consistency across KITTI-360, nuScenes, PandaSet, and Waymo) in **[`qherau/avoptim-benchmark`](https://github.com/qherau/avoptim-benchmark)**.

## Related Papers & Repositories

| Paper | Venue | Project Page | Paper | Code |
| --- | --- | --- | --- | --- |
| **MOISST** | IROS 2023 | [qherau.github.io/MOISST](https://qherau.github.io/MOISST/) | [arXiv:2303.03056](https://arxiv.org/abs/2303.03056) | [qherau/neural-calibration](https://github.com/qherau/neural-calibration) |
| **SOAC** | CVPR 2024 | [qherau.github.io/SOAC](https://qherau.github.io/SOAC/) | [arXiv:2311.15803](https://arxiv.org/abs/2311.15803) | [qherau/neural-calibration](https://github.com/qherau/neural-calibration) |
| **3DGS-Calib** | IROS 2024 Oral | [qherau.github.io/3DGS-Calib](https://qherau.github.io/3DGS-Calib/) | [arXiv:2403.11577](https://arxiv.org/abs/2403.11577) | [qherau/neural-calibration](https://github.com/qherau/neural-calibration) |
| **AVoptim / MOISST++** | IEEE RA-L 2026 | [qherau.github.io/AVoptim](https://qherau.github.io/AVoptim/) | [arXiv:2504.15776](https://arxiv.org/abs/2504.15776) | [qherau/neural-calibration](https://github.com/qherau/neural-calibration) · [qherau/avoptim-benchmark](https://github.com/qherau/avoptim-benchmark) |

## Citation

```bibtex
@article{herau2026refining,
  title = {Refining Ground Truth Poses in Autonomous Driving Datasets via Neural Rendering},
  author = {Herau, Quentin and Piasco, Nathan and Bennehar, Moussab and Roldao, Luis and Tsishkou, Dzmitry and Liu, Bingbing and Migniot, Cyrille and Vasseur, Pascal and Demonceaux, C\'edric},
  journal = {IEEE Robotics and Automation Letters},
  year = {2026},
  doi = {10.1109/LRA.2026.3732898},
  eprint = {2504.15776},
  archivePrefix = {arXiv}
}
```

---

*This repository hosts the static GitHub Pages project website at `https://qherau.github.io/AVoptim/`.*
