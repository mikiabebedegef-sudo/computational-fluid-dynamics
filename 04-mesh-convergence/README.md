# Mesh Lab — Richardson extrapolation & GCI

Evaluate three systematically refined grids and estimate discretization uncertainty.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Mesh Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

For constant r = h₂/h₁ = h₃/h₂, p = ln(|(f₃−f₂)/(f₂−f₁)|)/ln r; f_ext = f₁ + (f₁−f₂)/(rᵖ−1); GCI_fine = 1.25 |(f₁−f₂)/f₁|/(rᵖ−1).

## Limitations

Requires monotonic convergence, positive observed order and equal refinement ratio. GCI is not a statistical confidence interval. Rejects oscillatory or degenerate data.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
