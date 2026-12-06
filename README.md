# Coach Tommy Tiles

Offline OSM raster tiles (zooms 10-16) for the Coach Tommy Verifier events,
served by GitHub Pages at
<https://michal-fularz.github.io/coach-tommy-tiles/>.

The verifier loads tiles from this repo via its Leaflet tile URL, so the
main [coach-tommy-verifier](https://github.com/Michal-Fularz/coach-tommy-verifier)
repo stays slim. Tiles are an immutable snapshot of OSM at download time.

## Updating

Run `download_tiles.py` in the verifier repo — it fills `tiles/` for all
events in `data.js` (per-event bounds, skips existing files). Then sync the
new tiles here and push:

```bash
rsync -a --ignore-existing ~/p/coach-tommy-verifier/tiles/ tiles/
git add -A && git commit -m "tiles: <what/why>" && git push
```
