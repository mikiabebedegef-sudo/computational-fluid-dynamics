# Cavity Lab — Streamfunction–vorticity flow solver

Compute a dimensionless two-dimensional lid-driven cavity using explicit vorticity transport and iterative Poisson solves.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Cavity Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

ω = −∇²ψ; u = ∂ψ/∂y, v = −∂ψ/∂x. Explicit upwind advection and centered diffusion advance ω; Jacobi sweeps solve ∇²ψ = −ω. No-slip walls use a wall-vorticity approximation; the top lid moves at unit speed.

## Limitations

Dimensionless square cavity, initially at rest. Coarse educational transient solution; finite Poisson sweeps and corner singularities limit accuracy. Not a converged or validated industrial CFD result.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
