# Computational Fluid Dynamics

**Miki Abebe Degef | Scientific computing portfolio**

Ten independent AI-assisted educational applications with documented analytical and numerical models, synthetic datasets, and verification checks. Not validated industrial CFD software.

| Project | Model |
|---|---|
| [Reynolds Lab](01-reynolds-number/README.md) | Dimensionless flow regimes |
| [Pipe Flow Lab](02-pipe-flow/README.md) | Darcy–Weisbach pressure loss |
| [Boundary Layer Lab](03-boundary-layer/README.md) | Flat-plate boundary layer |
| [Mesh Lab](04-mesh-convergence/README.md) | Richardson extrapolation & GCI |
| [Turbulence Lab](05-turbulence-comparison/README.md) | Model-to-reference comparison |
| [Cavity Lab](06-lid-driven-cavity/README.md) | Streamfunction–vorticity flow solver |
| [Transport Lab](07-two-dimensional-cfd/README.md) | Two-dimensional viscous Burgers solver |
| [Validation Lab](08-cfd-validation/README.md) | Quantitative validation toolkit |
| [Flow ML Lab](09-ai-flow-predictor/README.md) | Train a regression surrogate |
| [Flow Vision](10-flow-field-visualizer/README.md) | Analytical vector fields |

Open any project’s `index.html` in a browser.

## Verification summary

All ten default configurations passed their five mathematical checks (50/50 in total) and independent Chromium/Playwright smoke tests. Browser checks cover loading, playback, scrubbing, reset, CSV downloads, narrow-screen layout, and invalid inputs where applicable. These are development checks, not independent engineering validation. To reproduce them, install `playwright` with Python and provide a Chromium executable (`CHROMIUM_PATH` defaults to `/usr/bin/chromium`). Run `python test_browser.py` from each project folder. Tests load the exact HTML source into a browser and regenerate the two screenshots.

## Selected application views

![Cavity flow result](06-lid-driven-cavity/results.png)

![ML training result](09-ai-flow-predictor/results.png)

## Important scope distinctions

- Turbulence and validation tools default to synthetic paired datasets; they do not solve RANS turbulence models or claim validation against measurements from LUT.
- The lid-driven cavity app is a transient incompressible streamfunction–vorticity solver on a coarse educational mesh; it is not a converged reference result.
- The separate 2D transport solver solves the viscous Burgers system, not full pressure-coupled incompressible Navier–Stokes.
- The ML application trains a polynomial-feature regression model on synthetic analytical laminar profiles, not a deep neural network trained on real CFD fields.
- Flow animations in the basic calculators are illustrative. Cavity and transport playback display computed numerical snapshots; the flow-field visualizer uses analytical pathlines.
