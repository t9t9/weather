# Credits

These are the assets inside `Weather.html`.

## Music

| Work | Artist | License |
| --- | --- | --- |
| [Permafrost](https://www.scottbuckley.com.au/library/permafrost/) | Scott Buckley | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

```
'Permafrost' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au
```

Changes: loudness adjusted and re-encoded. The film uses a 30-second excerpt mixed with weather sound. If you share a recording in which the music can be heard, include the credit above.

## Materials (Poly Haven, CC0)

| Material | Artist |
| --- | --- |
| [Leafy Grass](https://polyhaven.com/a/leafy_grass) | Charlotte Baglioni |
| [Withered Grass](https://polyhaven.com/a/withered_grass) | Charlotte Baglioni |
| [Aerial Grass Rock](https://polyhaven.com/a/aerial_grass_rock) | Rob Tuytel |
| [Aerial Rocks 02](https://polyhaven.com/a/aerial_rocks_02) | Rob Tuytel |
| [Aerial Rocks 04](https://polyhaven.com/a/aerial_rocks_04) | Rob Tuytel |
| [Forest Ground 01](https://polyhaven.com/a/forrest_ground_01) | Rob Tuytel |
| [Snow 02](https://polyhaven.com/a/snow_02) | Rob Tuytel |
| [River Small Rocks](https://polyhaven.com/a/river_small_rocks) | Rob Tuytel, Rico Cilliers |
| [Dry Riverbed Rock](https://polyhaven.com/a/dry_riverbed_rock) | Amal Kumar |
| [Weathered Planks](https://polyhaven.com/a/weathered_planks) | Dimitrios Savva, Dario Barresi |

## Models (Poly Haven, CC0)

| Model | Artist |
| --- | --- |
| [Fir Tree 01](https://polyhaven.com/a/fir_tree_01) | Rob Tuytel (photography), Rico Cilliers (model) |
| [Fir Sapling Medium](https://polyhaven.com/a/fir_sapling_medium) | Rob Tuytel (photography), Rico Cilliers (model) |
| [Grass Medium 01](https://polyhaven.com/a/grass_medium_01) | Rob Tuytel (photography), Rico Cilliers (model) |
| [Shrub 04](https://polyhaven.com/a/shrub_04) | Rico Cilliers |
| [Boulder 01](https://polyhaven.com/a/boulder_01) | Rico Cilliers |
| [Namaqualand Boulder 05](https://polyhaven.com/a/namaqualand_boulder_05) | Jenelle van Heerden (model), Dario Barresi (photography) |
| [Namaqualand Boulder 06](https://polyhaven.com/a/namaqualand_boulder_06) | Jenelle van Heerden (model), Greg Zaal (photography) |
| [Rock 07](https://polyhaven.com/a/rock_07), [Rock 09](https://polyhaven.com/a/rock_09) | Jenelle van Heerden |

Changes: materials were packed into compressed 2048-pixel textures, and models into binary files with three levels of detail.

## Terrain (public domain)

[Terrain Tiles](https://registry.opendata.aws/terrain-tiles/), Grand Teton area, Wyoming. Source elevation data: USGS 3DEP. It was resampled to a 2048 × 2048 height map at 7 m spacing, and the plain around the road was smoothed. Forests and lakes are estimated from height and slope, not from vegetation surveys.

## Made for this project

The road, barn, fence, poles, wires and street lamps are generated in code. Grass blades and the road surface are drawn by shaders. Rain, wind, hail and thunder are synthesized without recordings.

## Open-source projects consulted

These projects were studied for structure and technique. No code was copied from them.

| Project | License | Consulted for |
| --- | --- | --- |
| [maxliebscher/AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) | MIT | Grouping weather in one state object, moving between presets, module design |
| [JolifantoBambla/webgpu-sky-atmosphere](https://github.com/JolifantoBambla/webgpu-sky-atmosphere) | MIT | Order of the atmosphere tables in WebGPU, aerial perspective volume |
| [ebruneton/precomputed_atmospheric_scattering](https://github.com/ebruneton/precomputed_atmospheric_scattering) | BSD-3-Clause | Physical constants and parameterization of the atmosphere |
| [takram-design-engineering/three-geospatial](https://github.com/takram-design-engineering/three-geospatial) | MIT | Cloud layers, cloud shadows, spreading work across frames |
| [SardineFish/raindrop-fx](https://github.com/SardineFish/raindrop-fx) | MIT | Drops merging and running on glass, condensation |
| [Noniv/web-ocean](https://github.com/Noniv/web-ocean), [Noniv/snowflow_demo](https://github.com/Noniv/snowflow_demo) | MIT | Handling particles and snow on the web |
| [Token-Gremlin/natural-disasters](https://github.com/Token-Gremlin/natural-disasters) | MIT | Staging of storm scenes |
| [SkyeShark/Eanpa-Sky](https://github.com/SkyeShark/Eanpa-Sky) | MIT | Compositing order of sky and clouds |
| [aipulsedaily/lightning-sim](https://github.com/aipulsedaily/lightning-sim) | MIT | Lightning branching |

## Papers and talks

- S. Hillaire, *A Scalable and Production Ready Sky and Atmosphere Rendering Technique* (EGSR 2020)
- A. Schneider, the *Nubis* series on volumetric clouds (SIGGRAPH 2015–2023)
- B. Wronski, *Volumetric Fog* (SIGGRAPH 2014)
- D. Atlas et al. (1973), terminal velocity of raindrops
- J. S. Marshall and W. M. Palmer (1948), raindrop size distribution
- A. A. Few (1969), thunder as overlapping shock waves from segments of the channel
- T. Sousa et al. and B. Karis, talks on temporal anti-aliasing and approximating reflections
- T. Sobotka, *AgX* tone mapping
- RyanKingArt, [Raining In the City Ambience](https://freesound.org/people/RyanKingArt/sounds/607228/) (CC0), a recording used only to compare the spectrum of the synthesized rain
