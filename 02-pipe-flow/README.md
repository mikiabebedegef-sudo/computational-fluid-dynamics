# Pipe Flow Lab — Darcy–Weisbach pressure loss

Calculate distributed pressure losses, friction factor and pumping power for a straight circular pipe.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Pipe Flow Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

Re = ρUD/μ; Darcy f = 64/Re (laminar), or Haaland approximation in turbulent flow. Δp = f(L/D)ρU²/2. Q = UπD²/4, hydraulic power = Δp Q. A linear interpolation in transition is illustrative only.

## Limitations

Steady, fully developed, incompressible flow; excludes fittings, elevation and pump efficiency. Haaland is an approximation; transition is uncertain.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
