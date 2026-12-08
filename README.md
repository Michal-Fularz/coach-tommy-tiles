# Coach Tommy Tiles

![Coach Tommy Tiles](assets/hero.jpg)

Offline OSM raster tiles (zooms 10-16) for the Coach Tommy Verifier events,
served by GitHub Pages at
<https://michal-fularz.github.io/coach-tommy-tiles/>.

The verifier loads tiles from this repo via its Leaflet tile URL, so the
main [coach-tommy-verifier](https://github.com/Michal-Fularz/coach-tommy-verifier)
repo stays slim. Tiles are a snapshot of OSM at download time, kept in
lockstep with the verifier's `tiles/`: only a ~2 km corridor around each
event's course + rider tracks is covered, and tiles are recompressed
(pngquant + oxipng, visually lossless) when the corridor is re-cut.

## Updating

Run `download_tiles.py` in the verifier repo — it downloads every tile
within ~2 km of any course or rider point in the verifier's per-event
bundles (`data/app/<event>.js`; corridor tiling, skips existing files).
Then sync the whole tree here and push:

```bash
rsync -a --delete ~/p/coach-tommy-verifier/tiles/ tiles/
git add -A && git commit -m "tiles: <what/why>" && git push
```

`--delete` makes this repo mirror the verifier's `tiles/`, so tiles pruned
there (e.g. when the corridor set is recomputed) disappear here too.

Changes go through a feature branch + PR; merging to `main` triggers the
deploy. Deploys run via GitHub Actions on push. Note the Pages CDN can
serve 404s for a few minutes after a push while the new deployment
propagates.
