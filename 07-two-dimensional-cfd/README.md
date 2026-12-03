# Transport Lab — Two-dimensional viscous Burgers solver

Simulate nonlinear convection and viscous diffusion of a two-component velocity field on a periodic domain.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Transport Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

∂u/∂t + u∂u/∂x + v∂u/∂y = ν∇²u; ∂v/∂t + u∂v/∂x + v∂v/∂y = ν∇²v. Explicit first-order upwind advection and centered diffusion on a uniform periodic grid.

## Limitations

A simplified viscous Burgers system, not an incompressible Navier–Stokes solver: no pressure projection, no divergence constraint. Numerical diffusion and finite grids affect accuracy.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
