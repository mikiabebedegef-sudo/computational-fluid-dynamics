# Reynolds Lab — Dimensionless flow regimes

Explore how density, viscosity, velocity and characteristic length affect the Reynolds number.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Reynolds Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

Re = ρUD/μ. Indicative internal pipe-flow bands: Re < 2300 laminar, 2300–4000 transitional, Re ≥ 4000 turbulent. Laminar profile is parabolic; turbulent animation uses an illustrative power-law profile.

## Limitations

Regime thresholds are approximate and geometry dependent. Particle motion is schematic, not a CFD solution.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
