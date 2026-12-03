# Validation Lab — Quantitative validation toolkit

Paste paired reference and simulation data to assess error and agreement.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Validation Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

Error = prediction − reference. RMSE, MAE, mean bias and R² describe paired agreement. R² is undefined for constant reference data.

## Limitations

Synthetic default data; no claim of experimental validation. Input must use matched positions and consistent units. Metrics do not establish uncertainty, mesh independence or physical validity.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
