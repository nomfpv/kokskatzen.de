<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/hero-still.webp">
  <img src="docs/hero.webp" alt="kokskatzen.de, a foggy road with a sign: welcome to nowhere" width="100%">
</picture>

<h3 align="center"><a href="https://kokskatzen.de">kokskatzen.de</a></h3>

<p align="center">One HTML file and a small WebGL engine.<br>No framework, no build step, no tracking.</p>

<img src="docs/places.webp" alt="three scenes: the road, the signal, and a snow globe in december" width="100%">

## why it looks like a PS1

<img src="docs/dither.webp" alt="the sign up close, without and with the 4 by 4 bayer dither" width="100%">

Drawn at around 240 rows, scaled up with nearest-neighbour sampling, with vertex snapping and affine textures. All textures
are drawn by code at load time.

It runs at your display's refresh rate while you scroll and at about 30 fps when idle. If frames come in slow, it lowers the
resolution in steps down to 55%. Scenes that are off-screen or in a hidden tab don't render.

## it snows from 1 to 26 december

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/snow-still.webp">
  <img src="docs/snow.webp" alt="the same road in december, with snow and lights" width="100%">
</picture>

| in the url | |
|---|---|
| [`?season=xmas`](https://kokskatzen.de/?season=xmas) | snow now. `fog` for none, `auto` for the calendar |
| [`?noise=low`](https://kokskatzen.de/?noise=low) | stops motion. `off` also drops the dither, `on` is everything |

Both are remembered per device. `prefers-reduced-motion` counts as `low`.

## run

```sh
python -m http.server 8000
```

It needs a server, not `file://`, because the cat mesh is loaded with `fetch`. The audio
track isn't included. Put one at `audio/theme.mp3`; if the file is missing, the volume
control hides itself.

<details>
<summary><b>files</b></summary>
<br>

```
index.html      page, clock, audio
404.html
cat.bin         cat mesh
fog/
  fog.css       tokens and components
  fog.js        season and noise switches
  fog3d.js      webgl engine: road, signal, globe
  fonts/
stills/         shown until the scene has drawn
img/            project thumbnails
```

</details>

<sub>Inter and Cormorant Garamond, [SIL OFL 1.1](https://openfontlicense.org)</sub>
