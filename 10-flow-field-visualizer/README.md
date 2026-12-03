# Flow Vision — Analytical vector fields

Inspect velocity arrows, vorticity and animated passive tracers in idealized flow fields.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Flow Vision](preview.png)

![Calculated results and animation state](results.png)

## Model

Rotation: u=−ay, v=ax, ω=2a. Shear: u=ay, v=0, ω=−a. Saddle: u=ax, v=−ay, ω=0. All three are divergence-free. Tracer trajectories use closed-form pathlines.

## Limitations

Analytical, dimensionless fields rather than imported CFD results. Tracers are clipped to the displayed domain; no walls, pressure or turbulence are modelled.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
