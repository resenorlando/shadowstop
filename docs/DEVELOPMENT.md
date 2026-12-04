# ShadowStop development guide

## Code map

| Path | Responsibility |
| --- | --- |
| [shadowstop/sun.py](../shadowstop/sun.py) | Solar azimuth and elevation |
| [shadowstop/geometry.py](../shadowstop/geometry.py) | Ray casting through buildings, canopies and tree crowns |
| [shadowstop/engine.py](../shadowstop/engine.py) | Shade scores, buildability checks and proposal verdicts |
| [shadowstop/materials.py](../shadowstop/materials.py) | Material opacity, indicative costs and service life |
| [shadowstop/osm.py](../shadowstop/osm.py) | Stop discovery, scene construction and caching |
| [shadowstop/argon.py](../shadowstop/argon.py) | Photo interpretation, design proposals and illustrations |
| [shadowstop/server.py](../shadowstop/server.py) | FastAPI service |
| [web/](../web/) | Three.js viewer and Leaflet map |
| [tests/](../tests/) | Geometry, constraint and API checks |

Run `python -m pytest -q` before committing. The tests run offline and use the
recorded Hackney Town Hall baseline and accepted design to catch score drift.
Keep verifier inputs, material properties, cost and decisions deterministic.
Never commit credentials or unlabelled generated imagery.

## API and configuration

The running service exposes interactive API documentation at
[localhost:8000/docs](http://localhost:8000/docs). Core routes include
`GET /api/scan` for ranked stops, `GET /api/scene/demo` for the example scene,
`POST /api/score` for shade scores and `POST /api/propose` for design attempts.
The [scene schema](../SCENE_SCHEMA.md) documents scene coordinates and geometry.

The live integrations use `GEMINI_API_KEY`. Proposal retries use the Interactions
API with a `generate_content` fallback. The `SHADOWSTOP_THINKING` environment
variable controls the reasoning level and defaults to `low`.

## Docker

```bash
docker build -t shadowstop .
docker run --rm -p 8000:8000 shadowstop
```

Pass `-e GEMINI_API_KEY` to forward a key from your local environment. The
container honours the `PORT` environment variable.

## Demo media

The [hook film](shadowstop_hook.mp4) can be rebuilt with
`python showcase-tools/render_hook.py`. To regenerate the ray-cast data film,
install Matplotlib and run `python showcase-tools/render_film.py`. The browser
story is available at [localhost:8000/story_v1.html](http://localhost:8000/story_v1.html).

To record the browser story, run the following from `showcase-tools/` with the
server running and network access for map tiles.

```bash
npm install
npx playwright install chromium
node record.js
```

The recording is saved to `showcase-tools/out/shadowstop_demo.mp4` from the
repository root.
