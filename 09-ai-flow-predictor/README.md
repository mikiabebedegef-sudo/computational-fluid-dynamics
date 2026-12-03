# Flow ML Lab — Train a regression surrogate

Learn a synthetic laminar velocity profile family from samples and evaluate predictions on an unseen pressure-gradient scale.

Independent educational application in Miki Abebe Degef’s CFD portfolio. Newly developed with AI assistance; not an original course submission.

## Run

Open `index.html` in a modern browser. No external runtime required. Enter parameters, select **Apply inputs**, then **Play**, pause or scrub the animation timeline. **Export CSV** saves calculated results.

## Actual application

![Browser screenshot of Flow ML Lab](preview.png)

![Calculated results and animation state](results.png)

## Model

Synthetic target u(y,g) = g(1−y²), y ∈ [−1,1]. Train linear output weights on polynomial features [1,y,y²,g,gy,gy²] by batch gradient descent. Evaluate against the known target at a held-out gradient.

## Limitations

Educational regression surrogate, not a deep neural network or production CFD model. Training uses generated laminar profiles, not experimental or real CFD data.

## Verification

Five built-in mathematical checks appear under Mathematics and verification. Run `python test_browser.py` with Playwright and Chromium installed (set `CHROMIUM_PATH` if required). Tests check actual browser rendering, playback, scrub, CSV and narrow-screen layout.
