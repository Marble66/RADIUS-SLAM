<p align="center">
  <h1 align="center">RADIUS-SLAM: Mutual Map–Pose Optimization via Bidirectional Anisotropic Uncertainty Propagation</h1>
  <p align="center">
    <strong>Jingyuan Xu</strong>
    ·
    <strong>Zhiyuan Rao</strong>
    ·
    <strong>Chuang Ma</strong>
    ·
    <strong>Dunbin Shen</strong>
    ·
    <strong>Zhixuan Sun</strong>
    ·
    <strong>Hongyu Wang</strong>
  </p>
  <p align="center">Dalian University of Technology</p>
  <p align="center"><strong>Under review at IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)</strong></p>
</p>

<p align="center">
  <img src="./media/teaser.png" alt="teaser" width="60%">
</p>

> **The code will be released upon acceptance.**

## Abstract

The development of 3D foundation models has provided rich geometric priors for visual simultaneous localization and mapping (SLAM). However, existing SLAM methods based on 3D priors lack an effective mechanism for mutual optimization of the map and poses. Consequently, map errors introduced by unreliable observations arising from dynamic interference and static degeneracy are difficult to correct adequately. These errors continue to affect subsequent pose estimation, leading to reduced localization accuracy or even tracking failure. To address this issue, we propose RADIUS-SLAM, a robust visual SLAM system that requires no additional training. To enable mutual optimization of the map and poses, we build per-point anisotropic uncertainty models for geometry and matching and continuously accumulate constraint information in different directions through cross-frame observations. On this basis, we propagate map geometric uncertainty to the residual space of pose optimization and pose uncertainty to the 3D space of map fusion. Through this bidirectional propagation mechanism, we combine the geometric prediction capability of 3D priors with the continuous optimization capability of SLAM. Experimental results on five benchmark datasets covering dynamic and static environments demonstrate the excellent robustness and generalization capability of our method.

## Overview

<p align="center">
  <img src="./media/architecture.png" alt="architecture" width="100%">
</p>

## Citation

The citation will be added after publication.

## License

RADIUS-SLAM is built upon [MASt3R-SLAM](https://github.com/rmurai0610/MASt3R-SLAM) and is released under the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license. See `LICENSE.md` for details.

## Contact

For questions, please open an issue.
