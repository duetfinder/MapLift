<h2 align="center">MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery</h2>

<blockquote>
  <p>Jingfeng Wang · Ganchao Liu · Yichen Yang · Cheng Bi · Yang Zhao<br>
  <sub>School of Artificial Intelligence, OPtics and ElectroNics (iOPEN), Northwestern Polytechnical University</sub></p>
</blockquote>

<p align="center">
  <a href="https://arxiv.org/abs/2612.14409" title="arXiv:2612.14409"><img src="figures/badges/arxiv.svg" alt="arXiv"></a>
  <a href="https://duetfinder.github.io/MapLift-page/"><img src="figures/badges/project.svg" alt="Project Page"></a>
  <a href="https://huggingface.co/spaces/EthanVVS/MapLift-Demo" title="Run MapLift on Hugging Face"><img src="figures/badges/demo.svg" alt="Hugging Face Demo"></a>
</p>

MapLift reconstructs buildings from overlapping, terrain-orthorectified satellite maps acquired on different dates. Rooftops appear displaced in different directions across these maps. Given RGB and ground sampling distance (GSD), MapLift uses those displacements to predict a dense 3D point for each pixel in a shared metric frame.

## News

- [2026/12/10] Our MapLift paper is available on [arXiv](https://arxiv.org/abs/2612.14409).
- [2026/12/10] The [interactive project page](https://duetfinder.github.io/MapLift-page/) and [online demo](https://huggingface.co/spaces/EthanVVS/MapLift-Demo) are live.

## Release Status

- [x] [Paper](https://arxiv.org/abs/2612.14409)
- [x] [Project page and interactive visualizations](https://duetfinder.github.io/MapLift-page/)
- [x] [Online reconstruction demo](https://huggingface.co/spaces/EthanVVS/MapLift-Demo)
- [x] [Sample predictions](https://huggingface.co/spaces/EthanVVS/MapLift-Demo/tree/main/examples)
- [ ] Inference code
- [ ] Pretrained checkpoints
- [ ] Benchmark used in this paper and its processing tools

![Three historical maps of central London alongside the reconstruction from all six views of the tile](figures/london-tile.webp)

The London tile above shows three of its six observations and the joint prediction, colored by the input imagery. Explore individual views, geometry labels and predictions on the [project page](https://duetfinder.github.io/MapLift-page/).

## Demo

Explore the sample scenes or upload 1–6 terrain-orthorectified maps of the same location in the [Hugging Face demo](https://huggingface.co/spaces/EthanVVS/MapLift-Demo). Enter the ground sampling distance in metres per pixel to reconstruct the scene and download its pointmaps.

Explore the [interactive London reconstruction](https://duetfinder.github.io/MapLift-page/london/) to see predictions from 468 observations across 81 tiles covering 4.43 km².

![Oblique view of the London point cloud assembled from all 81 tiles](figures/london-city.webp)

## Method

![MapLift architecture from multi-view image features and GSD to per-view pointmaps](figures/method.png)

Shared multi-view features predict surface height, per-view projection and relative registration. These predictions and the map grid place all observations in one 3D coordinate frame.

## Results

In the two method comparisons, **bold** marks the best value and <ins>underlining</ins> the second distinct value in each column. Ties share a rank.

### Four-view building reconstruction

How accurately do four overlapping maps recover building geometry? Training on Sat3D alone gives MapLift a 3D error of 3.714 m in Seattle and 2.643 m on US3D, below all seven public checkpoints. Adding US3D training lowers the US3D error to 1.856 m.

| Method | Seattle 3D ↓ | Seattle Z ↓ | Seattle XY ↓ | US3D 3D ↓ | US3D Z ↓ | US3D XY ↓ |
| --- | --- | --- | --- | --- | --- | --- |
| VGGT | 39.537 | 9.710 | 35.726 | 20.398 | 7.277 | 16.889 |
| VGGT-Ω | 19.825 | 10.246 | 14.008 | 22.519 | 17.743 | 10.734 |
| π³ | 47.000 | 10.512 | 43.384 | 18.080 | 5.389 | 15.738 |
| DA3 (GIANT-1.1) | 16.816 | 8.867 | 12.080 | 20.089 | 14.583 | 11.715 |
| MapAnything | 22.020 | 9.806 | 16.923 | 12.387 | 4.948 | 10.066 |
| DUSt3R (AerialMegaDepth) | 10.125 | 8.298 | 4.454 | 11.538 | 8.003 | 7.105 |
| MASt3R (AerialMegaDepth) | 9.353 | 7.696 | 4.056 | 8.632 | 6.502 | 4.622 |
| MapLift (XYZ) | 4.916 | 3.989 | 2.221 | 2.966 | 2.184 | 1.666 |
| MapLift (Sat3D only) | **3.714** | **3.184** | **1.423** | <ins>2.643</ins> | <ins>2.160</ins> | <ins>1.219</ins> |
| MapLift (Sat3D + US3D) | <ins>3.768</ins> | <ins>3.234</ins> | <ins>1.444</ins> | **1.856** | **1.557** | **0.835** |

Table 2 reports reference-building 3D, vertical (Z) and horizontal (XY) errors in metres after a shared Sim(3) alignment. Cities are weighted equally. The seven public checkpoints use RGB. MapLift also uses GSD.

### Effect of additional views

![Building point error for 1, 2 and 4 maps: Seattle 5.288, 4.080 and 3.764 m; US3D 2.796, 2.119 and 1.862 m.](figures/view-count.png)

With locations and reference maps fixed, increasing the input from one map to four reduces building error by 28.8% in Seattle (90 sites) and 33.4% on US3D (262 sites).

### Joint prediction and surface fusion

The same four inputs, weights and fusion procedure are used for both routes (Table 3). All-view and reference-fit errors are building point distances after their respective SE(3) fits. F1 scores fused surfaces at 1 m.

| Dataset | Prediction | All views (m) ↓ | Reference fit (m) ↓ | F1 at 1 m ↑ |
| --- | --- | --- | --- | --- |
| Seattle | Independent | 5.698 | 5.286 | 0.457 |
| Seattle | Joint | 3.798 | 3.654 | 0.519 |
| US3D | Independent | 3.379 | 3.251 | 0.530 |
| US3D | Joint | 2.130 | 2.087 | 0.575 |

### Three-view satellite stereo

How do map-based predictions compare with satellite stereo on the same three acquisitions? S2P has the lowest error on shared building pixels (1.195 m) and covers 56.01% of the target. MapLift (Sat3D + US3D) reaches 1.226 m with 100% coverage using orthorectified RGB maps and GSD, without RPCs.

| Method | Input | Common-point error (m) ↓ | Building coverage ↑ |
| --- | --- | --- | --- |
| S2P | Sensor RGB + RPC | **1.195** | <ins>56.01%</ins> |
| SatMVS | Sensor RGB + RPC | 14.886 | **100%** |
| GeoRay | Sensor RGB + RPC | 2.969 | **100%** |
| MapLift (Sat3D only) | Map RGB + GSD | 1.669 | **100%** |
| MapLift (Sat3D + US3D) | Map RGB + GSD | <ins>1.226</ins> | **100%** |

Table S13 covers 90 sites in Jacksonville and Omaha. SE(3) error uses building pixels recovered by all five methods at the 89 sites with common support. Coverage uses all target building pixels at all 90 sites. GeoRay was trained on US3D (test-tile overlap unknown). SatMVS uses WHU-TLC weights.

## Sat3D dataset access

Sat3D and its processing pipeline are being prepared for release. [Register for Sat3D access](https://docs.google.com/forms/d/e/1FAIpQLSfPcRPJLOTRwvv8q7tEqH2W5ioi2CE2sqthEx_N7w5ysK7Frw/viewform) to receive release instructions by email.

## License

MapLift inference code and pretrained weights use the same [FAIR Noncommercial Research License](LICENSE) as [VGGT-Ω](https://github.com/facebookresearch/vggt-omega). The license permits noncommercial research use. Third-party imagery is subject to its source terms; see the [demo image credits](https://huggingface.co/spaces/EthanVVS/MapLift-Demo/blob/main/examples/README.md).

## Citation

```bibtex
@misc{wang2026maplift,
  title  = {{MapLift}: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery},
  author = {Wang, Jingfeng and Liu, Ganchao and Yang, Yichen and Bi, Cheng and Zhao, Yang},
  year   = {2026},
  eprint = {2612.14409},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url = {https://arxiv.org/abs/2612.14409}
}
```
