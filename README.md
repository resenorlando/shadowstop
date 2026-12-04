# ShadowStop

ShadowStop maps bus stops with poor shade and tests shelter designs using solar geometry
and ray casting. It combines OpenStreetMap with street photos so transport planners can
compare shade, buildability and indicative costs before choosing which stops to upgrade.

[![Verifier tests](https://github.com/resenorlando/shadowstop/actions/workflows/tests.yml/badge.svg)](https://github.com/resenorlando/shadowstop/actions/workflows/tests.yml)

![ShadowStop's 3D viewer shows a bus shelter, its shadows, and before-and-after shade scores](docs/screenshot.png)

## Hackney Town Hall case study

A recorded run modelled a July day at the Hackney Town Hall bus stop. A solid roof
missed the minimum shade gain, and the first shade-sail proposal still let too much
sun reach the waiting area. The accepted design increased average shade from **14%
to 77%** at an indicative cost of **£3,350**, within the £8,000 budget.

The baseline and accepted design are checked against [saved scenes](scenes/) by the
[test suite](tests/). The [36-second walkthrough](docs/shadowstop_hook.mp4) shows
the proposal loop. The [42-second data film](docs/shadowstop_film.mp4) shows how shade
changes throughout the day.

## Run locally

```bash
python -m pip install -r requirements.txt
python -m uvicorn shadowstop.server:app --port 8000
```

Open [localhost:8000](http://localhost:8000) and select **Load demo**. The demo,
3D viewer and verifier work without a key. Set `GEMINI_API_KEY` in your environment
to enable live photo interpretation, design proposals and illustrations. On Windows,
`./run.ps1` can load the key from your user environment.

```bash
python -m pytest -q
```

## How it works

1. **Build the scene.** OpenStreetMap supplies stops, nearby buildings and trees.
   Gemini can use a street photo to correct details such as a clear shelter roof.
2. **Measure direct shade.** The verifier calculates the sun's position every
   15 minutes and casts rays from a 0.5 m grid at 1.2 m above the waiting area.
3. **Test a design.** A proposal needs at least 25 percentage points of average
   shade gain and 40% shade throughout the 11:00–16:00 peak-heat window when the sun
   is up. The verifier also checks budget, clearance, footprint and placement.
   Rejections include the time and sun angle so Gemini can revise the design.
4. **Review and export.** An operator can approve a verified design and export a
   council brief. A generated street image is labelled as an illustration.

Shade scores measure blocked direct sunlight at the sampling height. Building
heights and tree dimensions can be estimated where map data is incomplete.
Costs are indicative and designs require a separate engineering review.

## Project files

- [Development and API guide](docs/DEVELOPMENT.md)
- [Scene JSON schema](SCENE_SCHEMA.md)
- [Stage demo and fallback walkthrough](DEMO.md)
- [Deterministic verifier](shadowstop/engine.py)

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
(ODbL). The Mare Street photograph in the walkthrough is by Cjc13 via Wikimedia
Commons (CC BY-SA 3.0).
