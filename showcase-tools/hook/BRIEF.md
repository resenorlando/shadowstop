# ShadowStop hook film

The 36-second film follows a recorded design run at Hackney Town Hall. It shows
the ranked map scan, street photo, shade calculation, rejected designs, accepted
proposal and council brief. Use the saved data in
[`web/assets/hero.json`](../../web/assets/hero.json).

## Evidence and credits

- The stop is `osm-469771287`. It is modelled on 19 July 2026.
- The verifier measures 14% baseline shade and 77% with the accepted fabric
  shade sail. The design's indicative cost is £3,350.
- The first two candidates are a metal roof and a shade sail. Use the recorded
  counterexamples to show where each design falls short.
- Label the rendered after image as an illustration of the verified design.
- Credit the street photo as “Mare Street by Cjc13 (CC BY-SA 3.0, Wikimedia
  Commons)” and show “© OpenStreetMap contributors” on map scenes.

## Rendering

Render at 1920 × 1080 and 30 fps. The main panel is at x=552, y=96, with a width
of 1,336 px and a height of 840 px. The log fills the left column and captions
sit beneath the main panel.

The renderer is [`showcase-tools/render_hook.py`](../render_hook.py).
Its modules use Pillow and read the assets from the repository.
