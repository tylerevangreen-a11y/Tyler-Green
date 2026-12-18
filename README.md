# Tyler Green: video projects

| Folder | What it is |
|---|---|
| `coffeespot-reel/` | CoffeeSpot vertical reel (1080×1920) |
| `coffeespot-ad/` | CoffeeSpot ad, 16:9 and 9:16 |
| `coffeespot-fit-reel/` | CoffeeSpot fit reel |
| `reel-reviews/` | Notes reviewing other creators' reels |
| `tools/` | `soundtrack.py`, soundtrack and sound-effect helper |

## Rendering a video

Each project is an animated `index.html`. `render.cjs` plays it frame by frame in headless Chromium and encodes the frames with ffmpeg. It needs Node, Playwright and ffmpeg.

```bash
cd coffeespot-reel
node render.cjs                    # out/coffeespot-reel.mp4 at 30 fps
FPS=60 node render.cjs             # 60 fps
node render.cjs --poster 23.2      # out/poster.png
node render.cjs --stills 1,4.5,9   # out/stills/t-<sec>.png
```

## Where the finished videos are

`out/` folders aren't stored in git, because every re-render would add megabytes to the repo forever. The renders from December 2026 are on the [`archive/renders-2026-12`](../../tree/archive/renders-2026-12) branch. Keep new finished videos in Google Drive or a similar place.
