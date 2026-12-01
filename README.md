# Digital to Film

<p>
  <img src="assets/digital-to-film-card.png" alt="Digital to Film illustrated card" width="100%" />
</p>

I explore digital-to-film conversion through learned recipes and a simulation of photographic materials. The browser demos process photos on-device. My current headline model, **Scan-B**, develops a three-layer negative, exposes a separate paper emulsion, and computes the reflected print.

**[Open Scan-B →](https://ddrisco11.github.io/digitaltofilm_conversionmodel/chemistry.html)** · [How I trained the converter](converter/README.md) · [Dataset and photo credits](DATASET.md)

[![Park portrait developed with Scan-B](docs/chemistry/scan-b-card.jpg)](https://ddrisco11.github.io/digitaltofilm_conversionmodel/chemistry.html)

## Scan-B — current model

I kept the stochastic film writer and tuned the photographic paper toward a softer old-print appearance. Paper exposure is **0.36**, development is **42 steps** at replenishment **0.14**, scattering is **0.045**, and backing reflectance rises linearly from **0.88 at 400 nm to 0.96 at 700 nm**. These are experimental material assumptions, not a measured film-stock profile. The stronger amber response and compressed darkest tones remain limitations.

The demo accepts a photo and shows actual developer concentration, oxidized developer, coupler consumption, dye formation and reflected spectra at a selected pixel. It defaults to a 1600-pixel preview, offers original-resolution PNG export, and runs on-device. The browser uses the same paper settings as the Python experiment, with independent stochastic sampling and a different small sensitivity-variation field; outputs are not pixel-identical.

**[Open Scan-B →](https://ddrisco11.github.io/digitaltofilm_conversionmodel/chemistry.html)** · [Historical intermediaries](https://ddrisco11.github.io/digitaltofilm_conversionmodel/#history)

## Historical intermediaries

I preserve the [earlier chemistry studio](https://ddrisco11.github.io/digitaltofilm_conversionmodel/chemistry-history.html), [selective film grade](https://ddrisco11.github.io/digitaltofilm_conversionmodel/selective.html), [synthetic negative lab](https://ddrisco11.github.io/digitaltofilm_conversionmodel/negative.html), and [color emulsion lab](https://ddrisco11.github.io/digitaltofilm_conversionmodel/physics.html) as steps in the development of Scan-B. The following measurements describe those earlier experiments.

[Model and reproduction](experiments/silver/README.md) · [Detailed process whiteboard](docs/emulsion/path.svg)

![Spectral film exposure, stochastic grain activation, two development baths and paper reflection](docs/emulsion/path.svg)

### Why the first prints were dark

My initial enlarger exposure formed too much dye in paper highlights. I also assigned too much scattering to the dye-bearing coating, raising the black floor. I tested the paper with a uniform exposure wedge and printed the same synthetic negatives with each correction separately. That earlier correction used enlarger exposure 0.35 and coating scatter 0.01; Scan-B uses the settings above.

| Input gray | First print | Corrected print |
|---|---:|---:|
| Black, 0 | 67 | 25 |
| Middle gray, 128 | 84 | 123 |
| White, 255 | 134 | 227 |

Values describe the reference neutral-patch experiment before the subtle grain variation. I use the same material settings for every photograph. Parameters describe an invented material selected with synthetic targets.

![Park portrait before and after correcting the paper model](experiments/silver/paper-correction.jpg)

### Runtime and precision

I added an optional compiled development kernel that evaluates the same finite-difference and reaction equations. It reduces interpreter and allocation overhead. The benchmark records runtime, numerical differences in dye concentration, and the effect on rendered pixels. Image dimensions, iteration counts and spectral sampling remain full quality. [Reproducible benchmark](experiments/silver/native-benchmark.json)

The model uses relative reaction units, a fixed display spectrum, independent lateral chemistry grids, ideal bleach/fix endpoints, and a finite diffuse coating over a white backing. Its material properties are explicit experimental assumptions. The older [Color Emulsion Lab](https://ddrisco11.github.io/digitaltofilm_conversionmodel/physics.html) remains available as a separate experiment.

## Experimental synthetic negative lab

From the [experiment chooser](https://ddrisco11.github.io/digitaltofilm_conversionmodel/), open the [Synthetic negative lab](https://ddrisco11.github.io/digitaltofilm_conversionmodel/negative.html). I built this mode to test whether a digital photo can pass through a film-like intermediate before a separate model renders the print. **Inspect negative** shows the intermediate in display colors. **Gray calibration** balances the negative writer against a virtual gray ramp. The download exports the current view as a JPEG. The Python experiment can also save the actual 16-bit negative.

I approximated Fuji NPH400’s published density curves to generate the negative. The print reader sees only its 16-bit transmission values. I trained it on seven aligned negative/print pairs from three BlueNeg rolls. On two frames from a fourth roll, average absolute RGB error fell from 47.2 levels for a simple density stretch to 20.2 for the learned reader (0–255 scale). That measures the reader on real negatives. I still need matched digital, negative, and print captures to test end-to-end film fidelity. On the demo portrait, gray calibration brings the white shirt closer to neutral, while the foliage still shifts toward amber.

![Park portrait comparison across the original converter and both synthetic negative calibrations](experiments/negative/comparison.jpg)

### Where does DigitalFilm calibration help?

In the lab, I can switch the **DigitalFilm calibration** selector between the baseline, **A** (negative writer only), **B** (print reader only), and **C** (both). All three use the same gray-calibrated starting point and the reader receives only the negative. I fitted the two adjustments independently on the same 256 digital photos and 256 unpaired Gold 200 references. C applies both at their fitted strengths.

![Same portrait with baseline, writer-only, reader-only and both-stage DigitalFilm calibration](experiments/negative/branch-comparison.jpg)

On a separate 64 digital and 64 film image holdout, the mean gap between output and reference RGB quantiles was **24.21** for the baseline, **8.14** for A, **13.38** for B and **33.07** for C (0–255 scale, lower is closer). A best matched this color statistic; C stacked the corrections and washed out highlights on the park portrait. Images are unpaired, so the metric measures agreement between groups of images. It cannot establish stock fidelity or which result looks best.

BlueNeg image credit: **Copyrighted by Tien-Tsin Wong**. [Experiment, code and sources](experiments/negative/README.md) · [BlueNeg dataset](https://huggingface.co/datasets/ttgroup/blueneg-release) · [Per-frame scores](experiments/negative/scores.json)

## From training pairs to a browser demo

I wanted to see how much of a film recipe a small color transform could reproduce. I started with a fixed color lookup table, then trained a second model that adjusts its table to the brightness, contrast and red–blue balance of each photograph. The browser measures those properties on a 64 × 64 preview and applies the resulting table to the full-resolution image in a worker.

**Classic Negative** learns from 160 matched FilmSet input/recipe pairs. **Gold-inspired** adds a color correction estimated from 256 digital photographs and 256 unpaired film references in DigitalFilm. The second recipe is experimental. Scene content, lighting and film scanning can all influence those color statistics. [FilmSet](https://www.kaggle.com/datasets/xuhangc/filmset) · [DigitalFilm](https://huggingface.co/datasets/Richards-Sheehy-sudo/DigitalFilm_dataset)

## Results

In the original single-pass color benchmark on 48 held-out FilmSet pairs, the scene-aware model improved mean per-image PSNR by 0.25 dB over the fixed table. Higher values indicate closer agreement with the published Classic Negative recipe.

| Method | PSNR |
| --- | ---: |
| Original digital image | 25.98 dB |
| Fixed table | 37.49 dB |
| Scene-aware table | **37.73 dB** |

I also assembled a separate index of 39 real film/digital comparisons across 36 recorded scene groups. A blind review tool shows the film reference alongside randomized conversions. Human preference and stock fidelity remain open evaluation questions. [Pair index](pairs.csv) · [Measurements and training manifest](converter/README.md#training-and-test-results)

## Run it yourself

The static demo includes the model, a browser renderer and a HEIC decoder loaded on demand. From the repository root, run:

```sh
python3 -m http.server 8000 --directory docs --bind 127.0.0.1
```

Open [the local demo](http://127.0.0.1:8000). For batch processing, model retraining or offline evaluation, use the [Python converter instructions](converter/README.md). Run `python3 converter/export_web.py` after retraining to regenerate the browser weights.

## Sources and reuse

The manifests document source files, creators and available license information. Upstream datasets, research figures and the demo photograph have their own terms. Restricted photographs are represented by source links in the public repository. [Dataset provenance](DATASET.md) · [Training sources](converter/README.md) · [HEIC decoder credits](docs/vendor/README.md)
