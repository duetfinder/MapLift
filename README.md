<h2 align="center">MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery</h2>

<blockquote>
  <p>Jingfeng Wang · Ganchao Liu · Yichen Yang · Cheng Bi · Yang Zhao<br>
  <sub>School of Artificial Intelligence, OPtics and ElectroNics (iOPEN), Northwestern Polytechnical University</sub></p>
</blockquote>

<p align="center">
  <a href="#citation" title="Preprint citation · arXiv link pending"><img src="figures/badges/arxiv.svg" alt="arXiv"></a>
  <a href="https://duetfinder.github.io/MapLift-page/"><img src="figures/badges/project.svg" alt="Project Page"></a>
  <a href="https://huggingface.co/spaces/EthanVVS/MapLift-Demo" title="Run MapLift on Hugging Face"><img src="figures/badges/demo.svg" alt="Hugging Face Demo"></a>
</p>

MapLift reconstructs buildings from overlapping, terrain-orthorectified satellite maps acquired on different dates. Rooftops appear displaced in different directions across these maps. Given RGB and ground sampling distance (GSD), MapLift uses those displacements to predict a dense 3D point for each pixel in a shared metric frame.

![Three historical maps of central London alongside the reconstruction from all six views of the tile](figures/london-tile.webp)

The London tile above shows three of its six observations and the joint prediction, colored by the input imagery. Explore individual views, geometry labels and predictions on the [project page](https://duetfinder.github.io/MapLift-page/).

## TODO

We are preparing the inference code and Sat3D data for release. Updates will be posted here soon.

- [ ] Release the MapLift inference code and pretrained weights.
- [ ] Release the Sat3D dataset and its data-processing pipeline.

## Demo

Try an Atlanta example or upload 1–6 terrain-orthorectified maps of the same location in the [Hugging Face demo](https://huggingface.co/spaces/EthanVVS/MapLift-Demo). Enter the ground sampling distance in metres per pixel to reconstruct the scene and download its pointmaps.

Explore the [interactive London reconstruction](https://duetfinder.github.io/MapLift-page/london/) to see predictions from 468 observations across 81 tiles covering 4.43 km².

![Oblique view of the London point cloud assembled from all 81 tiles](figures/london-city.webp)

## Method

![MapLift architecture from multi-view image features and GSD to per-view pointmaps](figures/method.png)

Shared multi-view features predict surface height, per-view projection and relative registration. These predictions and the map grid place all observations in one 3D coordinate frame.

## Results

**Four-view building reconstruction.** Mean 3D point error on reference-view building pixels after one shared Sim(3) alignment. Values are in metres, with equal weight per city (Table 2).

| Method | Seattle ↓ | US3D ↓ |
| :--- | ---: | ---: |
| MASt3R (aerial weights, RGB only) | 9.353 | 8.632 |
| MapLift (Sat3D training only) | 3.714 | 2.643 |
| MapLift (Sat3D + US3D training) | 3.768 | 1.856 |

Seattle is held out from Sat3D training. The Sat3D-only model also tests transfer to US3D without US3D training.

Adding observations also improves metric reconstruction. With SE(3) alignment, increasing the input from one to four maps reduces error from **5.288 to 3.764 m (28.8%)** on the same 90 Seattle sites and from **2.796 to 1.862 m (33.4%)** on the same 262 US3D sites (Table S4).

## Sat3D dataset access

Sat3D and its processing pipeline are being prepared for release. The [dataset access page](https://duetfinder.github.io/MapLift-page/sat3d/) will link to a registration form for receiving access instructions.

## Citation

```bibtex
@misc{wang2026maplift,
  title  = {{MapLift}: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery},
  author = {Wang, Jingfeng and Liu, Ganchao and Yang, Yichen and Bi, Cheng and Zhao, Yang},
  year   = {2026},
  note   = {arXiv preprint}
}
```
