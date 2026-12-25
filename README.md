# Weather

Fog rolls in at dawn. A downpour floods the road, lightning splits the sky, and a rainbow follows.

Weather is a photorealistic demo that runs in your browser from a single HTML file. It has 16 kinds of weather, and each one dissolves into the next within a second. The clouds are volumetric, puddles fill in the rain, snow settles, and lightning lights the whole valley. Everything is drawn in real time with WebGPU, or with WebGL 2 where WebGPU is not available. There is no engine or rendering library underneath.

**[Run it in your browser](https://t9t9.github.io/weather/)** · [Watch the 30-second film](https://t9t9.github.io/weather/media/weather.mp4) · [Screenshots](#screenshots)

Posted on [X](https://x.com/xyzpixels/status/2136030997808582871) and [Threads](https://www.threads.com/@xyz.pixels/post/DhU3VSOktsM)

[![A tour of the weather: clouds, sunset, rain, lightning, snow and a rainbow](media/preview.gif)](https://t9t9.github.io/weather/media/weather.mp4)

> **Flashing lights:** the film, the preview above and the thunderstorm, distant storm and hail presets contain lightning flashes.

## Run it

Open [t9t9.github.io/weather](https://t9t9.github.io/weather/). It loads about 24 MB before it starts.

Use a recent browser with hardware acceleration, on a computer, phone or tablet. iPhones and iPads need iOS 16.4 or later. It has been tested in Chrome on Windows with an RTX 5090. The phone version has been tested in Chrome's phone emulation, not yet on real devices.

Weather sound and music are on from the start. Most browsers block sound until you interact with the page, so select **Start** (or press any key, or tap) and the music begins right away. If you click while it is loading, the Start screen is skipped.

## The film

[`media/weather.mp4`](https://t9t9.github.io/weather/media/weather.mp4) is 30 seconds long, 1920 × 1080 at 60 fps, with sound. Every scene was rendered by the demo itself at Ultra quality, frame by frame. The sound was recorded separately from the same sequence and mixed with the music.

| Time | Feature |
| --- | --- |
| 0:00 | Volumetric cumulus clouds |
| 0:03 | Physical sky at sunset |
| 0:05 | Volumetric fog |
| 0:07 | Rain and puddles |
| 0:09 | Rain on glass |
| 0:12 | Lightning |
| 0:14 | Distant storm |
| 0:16 | Hail |
| 0:18 | Snow at night |
| 0:21 | Blizzard |
| 0:23 | Yellow dust |
| 0:25 | Rainbow after the rain |
| 0:27 | Switching presets from the controls |

## Screenshots

All captured at 1920 × 1080 from the demo. Select an image to open it at full size.

### Sky and clouds

| | |
| --- | --- |
| [![Cumulus](media/screenshots/01-cumulus.jpg)](media/screenshots/01-cumulus.jpg) | [![Sunset](media/screenshots/02-sunset.jpg)](media/screenshots/02-sunset.jpg) |
| **Cumulus.** Clouds are ray-marched through 3D noise and drop moving shadows on the ground. Thin cirrus drifts above them. | **Sunset.** Sky color comes from simulated scattering in the atmosphere, so a low sun turns the mackerel sky and the valley orange. |
| [![Night sky](media/screenshots/03-night-sky.jpg)](media/screenshots/03-night-sky.jpg) | [![Aerial view](media/screenshots/05-aerial.jpg)](media/screenshots/05-aerial.jpg) |
| **Night sky.** The sun, moon and stars follow the date and time. Street lamps switch on after dark. | **Aerial view.** Seen from about 760 m up, haze builds with distance and low cloud covers the peaks. |

### Fog and dust

| | |
| --- | --- |
| [![Dawn fog](media/screenshots/04-fog.jpg)](media/screenshots/04-fog.jpg) | [![Yellow dust](media/screenshots/14-dust.jpg)](media/screenshots/14-dust.jpg) |
| **Dawn fog.** Patchy fog hugs the fields and thins with height, leaving the mountain tops faintly visible. | **Yellow dust.** Airborne dust absorbs blue light, tinting the whole scene and hiding the mountains. |

### Rain and hail

| | |
| --- | --- |
| [![Rain and puddles](media/screenshots/06-rain.jpg)](media/screenshots/06-rain.jpg) | [![Rain on a window](media/screenshots/07-window.jpg)](media/screenshots/07-window.jpg) |
| **Rain and puddles.** The road darkens as it gets wet, puddles collect rings from each drop, and the surface reflects the barn and trees. | **Rain on glass.** From the window view, drops gather, merge and run down through the condensation. |
| [![Hail](media/screenshots/10-hail.jpg)](media/screenshots/10-hail.jpg) | [![Rainbow after the rain](media/screenshots/15-rainbow.jpg)](media/screenshots/15-rainbow.jpg) |
| **Hail.** Hailstones fall with heavy rain and bounce off the road. | **After the rain.** The ground stays wet while a rainbow forms opposite the sun. |

### Storms

| | |
| --- | --- |
| [![Lightning](media/screenshots/08-lightning.jpg)](media/screenshots/08-lightning.jpg) | [![Distant storm](media/screenshots/09-distant-storm.jpg)](media/screenshots/09-distant-storm.jpg) |
| **Lightning.** Each bolt grows its own branches and flickers with repeated strokes, lighting the clouds, rain and ground. Thunder follows after a delay set by distance. | **Distant storm.** A storm cloud with an anvil top stands 34 km away under an otherwise open sky. |

### Snow

| | |
| --- | --- |
| [![Snow](media/screenshots/11-snow.jpg)](media/screenshots/11-snow.jpg) | [![Snow at night](media/screenshots/12-snow-night.jpg)](media/screenshots/12-snow-night.jpg) |
| **Snow.** Snow covers the field and the barn roof, with grass still showing through. | **Snow at night.** Street lamps light the falling flakes and the tire tracks in the road. |
| [![Blizzard](media/screenshots/13-blizzard.jpg)](media/screenshots/13-blizzard.jpg) | |
| **Blizzard.** Dense blowing snow hides the mountains and fades the barn and trees. | |

### Controls and graphics

| | |
| --- | --- |
| [![Controls](media/screenshots/16-controls.jpg)](media/screenshots/16-controls.jpg) | [![WebGL 2](media/screenshots/17-webgl2.jpg)](media/screenshots/17-webgl2.jpg) |
| **Controls.** Pick one of 16 presets with the mouse or its key, move the time of day, or tune clouds, precipitation and wind one value at a time. | **WebGL 2.** The same rain scene on the WebGL 2 backend. The shaders are written once and translated for it. |

### Phones and tablets

| | |
| --- | --- |
| [![Phone, portrait](media/screenshots/18-phone-portrait.jpg)](media/screenshots/18-phone-portrait.jpg) | [![Phone, landscape](media/screenshots/19-phone-landscape.jpg)](media/screenshots/19-phone-landscape.jpg) |
| **Portrait.** Swipe the bottom bar to pick a weather, walk with the round pad and switch views with the button on the right. The lens widens to suit the tall screen. | **Landscape.** The bottom bar folds into one row to leave more room for the scene. Tap the scene to hide every control. |

## Controls

| Input | Action |
| --- | --- |
| Drag / scroll | Look around / zoom |
| 1–9, 0, A–F | Change the weather (see below) |
| Arrow keys | Move |
| Page Up / Page Down | Rise / descend |
| Shift | Move faster |
| V / Shift + V | Next / previous view |
| H | Hide or show the controls |

Pick a weather in the bottom bar and it changes within a second. **Lightning** strikes on demand, and **Adjust** opens the detailed settings for quality, graphics and volume. The interface starts in English; **KOR** and **ENG** switch the language.

### On a phone or tablet

| Touch | Action |
| --- | --- |
| Drag | Look around |
| Pinch | Zoom |
| Round pad | Move |
| Button at the lower right | Next view |
| Tap the scene | Hide or show the controls |

Mobile devices start at the lighter **Mobile** quality and 30 fps. If the device falls behind, only the resolution of the scene drops, and it rises again when there is room. The Adjust panel has a 60 fps option and the language buttons. The screen stays on while you watch, and the sound pauses when you switch to another app.

### Weather keys

| Key | Weather | Key | Weather | Key | Weather | Key | Weather |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Clear | 5 | Overcast | 9 | Downpour | C | Blizzard |
| 2 | Cumulus | 6 | Dawn fog | 0 | Thunderstorm | D | Hail |
| 3 | Mackerel sky | 7 | Drizzle | A | Distant storm | E | Yellow dust |
| 4 | Mostly cloudy | 8 | Rain | B | Snow | F | After rain |

### Start with a chosen scene

Add options to the end of the address, for example [`index.html?wx=storm&view=road&hour=17`](https://t9t9.github.io/weather/?wx=storm&view=road&hour=17).

| Option | Values |
| --- | --- |
| `wx` | `clear` `fair` `mackerel` `broken` `overcast` `fog` `drizzle` `rain` `downpour` `storm` `supercell` `snow` `blizzard` `hail` `dust` `after` |
| `view` | `road` `barn` `low` `window` `sky` `high` `east` |
| `hour` | `0` to `24` |
| `tier` | `mobile` `low` `medium` `high` `ultra` |
| `fps` | `30` `60` (mobile devices only) |
| `api` | `webgpu` `webgl2` |
| `sound` | `0` starts muted |
| `lang` | `ko` starts in Korean |

If it runs slowly, lower **Quality** in the Adjust panel.

## Credits

Music: ['Permafrost' by Scott Buckley](https://www.scottbuckley.com.au/library/permafrost/), released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). www.scottbuckley.com.au

Rain, wind, hail and thunder are synthesized in the browser without recordings. Materials and models are from [Poly Haven](https://polyhaven.com/) (CC0), and the terrain is based on public-domain USGS elevation data. [CREDITS.md](CREDITS.md) lists every asset, along with the open-source projects and papers consulted.

Made with Claude Opus 5.6.
