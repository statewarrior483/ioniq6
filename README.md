# IONIQ 6 — Ultimate Red

A cinematic, scroll-driven showcase of the 2023 Hyundai IONIQ 6 SEL (Long Range RWD) in Ultimate Red Metallic, built with [three.js](https://threejs.org).

**Live site:** https://statewarrior483.github.io/ioniq6/

## Why

Just for fun. I own one, and Hyundai's own website doesn't do the car justice, so I made the page I wanted to see.

## What it does

You scroll, the camera moves. Each chapter frames the car differently and reveals a spec:

| Chapter | What you see |
| --- | --- |
| Hero | The car fades in out of a dark studio, headlights switch on, reflective floor |
| Design | Pure side profile with airflow lines traced from the real roofline (0.21 Cd) |
| Battery | The body turns to glass; the 77.4 kWh pack lights up in flowing green |
| Range | Energy flows from the pack to the rear motor — up to 305 miles |
| Charging | Top-down view, 10 → 80% in 18 minutes on 800-volt charging |
| Performance | The rear motor spins inside the x-ray body — 225 hp, 258 lb-ft |
| Wheels | Close-up of the 20-inch alloys as they start to turn |
| Pixels | Straight-on rear shot as the Parametric Pixel lamp lights up block by block |

After the story: close-up detail shots rendered from the model, a full spec grid and the configuration.

## Tech

- **three.js 0.170** loaded from a CDN through an import map — no build step, no dependencies to install
- `GLTFLoader` + Meshopt-compressed model (29 MB → 11 MB with `gltf-transform`)
- Custom clear-coat paint (`MeshPhysicalMaterial`), a generated studio environment map, and a `Reflector` floor
- Post-processing: `EffectComposer` → NaN-scrub pass → `UnrealBloomPass` → `OutputPass`
- Custom GLSL for the x-ray fresnel shell, the battery cells, the motor, the energy flow and the airflow lines
- Smoothed scroll progress drives camera keyframes with smootherstep easing

## Run it locally

The model loads over `fetch`, so open it through a local server rather than as a file:

```bash
python3 -m http.server 5173
```

Then visit http://localhost:5173.

## Structure

```
index.html          the whole site: markup, styles, scene and scroll choreography
models/ioniq6.glb   compressed 3D model
```

## Credits

- 3D model: ["Hyundai Ioniq 6 (2025)"](https://sketchfab.com/3d-models/hyundai-ioniq-6-2025-7b8a7d045b174ba9981c03cf8b6207c0) by geyges on Sketchfab, used under the [Sketchfab Free Standard license](https://sketchfab.com/licenses). The model file is included only so the site can load it; it is not offered for separate redistribution.
- IONIQ and Hyundai are trademarks of Hyundai Motor Company. This is an unofficial fan project, not affiliated with or endorsed by Hyundai.
- Specs are for the 2023 IONIQ 6 SEL Long Range RWD as published by Hyundai.
