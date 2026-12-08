<h2 align="center">MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery</h2>

<blockquote>
  <p>Jingfeng Wang · Ganchao Liu · Yichen Yang · Cheng Bi · Yang Zhao<br>
  <sub>School of Artificial Intelligence, OPtics and ElectroNics (iOPEN), Northwestern Polytechnical University</sub></p>
</blockquote>

<p align="center">
  <a href="#citation" title="Preprint citation · arXiv link pending"><img src="figures/badges/arxiv.svg" alt="arXiv"></a>
  <a href="https://duetfinder.github.io/MapLift-page/"><img src="figures/badges/project.svg" alt="Project Page"></a>
  <a href="#demo" title="Preview the London reconstruction"><img src="figures/badges/demo.svg" alt="Demo preview"></a>
</p>

MapLift reconstructs buildings from overlapping, terrain-orthorectified satellite maps acquired on different dates. Rooftops appear displaced in different directions across these maps. Given RGB and ground sampling distance (GSD), MapLift uses those displacements to predict a dense 3D point for each pixel in a shared metric frame.

![Three historical maps of central London alongside the reconstruction from all six views of the tile](figures/london-tile.webp)

The London tile above shows three of its six observations and the joint prediction, colored by the input imagery. Explore individual views, geometry labels and predictions on the [project page](https://duetfinder.github.io/MapLift-page/).

## TODO

We are preparing the inference code and Sat3D data for release. Updates will be posted here soon.

- [ ] Release the MapLift inference code and pretrained weights.
- [ ] Release the Sat3D dataset and its data-processing pipeline.

## Demo

Explore the [interactive London reconstruction](https://duetfinder.github.io/MapLift-page/london/). This preview shows predictions from 468 observations across 81 tiles covering 4.43 km². Online inference on your own maps is planned.

![Oblique view of the London point cloud assembled from all 81 tiles](figures/london-city.webp)

## Method

![MapLift architecture from multi-view image features and GSD to per-view pointmaps](figures/method.png)

Shared multi-view features predict surface height, per-view projection and relative registration. These predictions and the map grid place all observations in one 3D coordinate frame.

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
