---
layout: post
title: FFmpeg MOV to GIF
date: 2026-12-11 22:08:51
excerpt: How to convert from MOV to GIF with FFmpeg.
categories: ffmpeg mov gif bash
---

Convert `input.mov` to a looping `output.gif`:

```sh
ffmpeg -i input.mov -vf "fps=15,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop 0 output.gif
```

> The GIF keeps the video's original width and height.

Set the size to 640-pixel-wide by adding `scale=640:-1:flags=lanczos,`:

```sh
ffmpeg -i input.mov -vf "fps=15,scale=640:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop 0 output.gif
```

> To adjust the smoothness, update the `fps`.

Use `-loop 1` to make the GIF play once:

```sh
ffmpeg -i input.mov -vf "fps=15,scale=640:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop 1 output.gif
```
