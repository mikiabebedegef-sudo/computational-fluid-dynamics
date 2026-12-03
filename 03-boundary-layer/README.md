# Boundary Layer Lab — Flat-plate boundary layer

Visualize boundary layer growth and compare laminar and turbulent thickness correlations.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Boundary Layer Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

For a smooth flat plate at zero pressure gradient: Reₓ = Ux/ν. δ₉₉ ≈ 5x/√Reₓ (laminar) or 0.37x/Reₓ^(1/5) (fully turbulent). The velocity profile is an illustrative approximation, not the Blasius solution.

## Limitations

Incompressible, smooth flat plate, zero pressure gradient. Turbulent correlation assumes a turbulent layer from the leading edge. Transition is not predicted.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
