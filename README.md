# SPARC Iron Calibration

Per-pixel charge calibration of SPARC chips. Injection scans give each pixel's **ToT vs. injected voltage (Vh)**, and an **Fe-55** source supplies a known charge (1610 e) that turns Vh into electrons.

## Pipeline

```
s_curve.py  ──►  injection.py  ──►  calibrator.py  ◄──  iron55.py
threshold &      ToT vs Vh fit      ToT → charge        Fe-55 peak
noise            per pixel          (electrons)         per pixel
```


## Running

1. Set `CHIP` in `chips.py`.
2. Run `python calibrator.py`, which calls `s_curve.py`, `injection.py`, and `iron55.py`. These scripts can also be run separately. 

Plots go to `../sparcPlots/<chip>/` and caches to `../sparcCache/<chip>/`. Data is read from `../../Stephan/data/<chip>/` (`injection/` and `iron55/`).

**Requirements:** `numpy`, `scipy`, `matplotlib`, `tqdm`




| Script | What it does | Use from another script |
|---|---|---|
| **`s_curve.py`** | Fits an S-curve (error function) to the hit efficiency vs. Vh of every pixel, which gives its **threshold** and **noise** in mV. Plots the S-curves, chip maps and histograms. | `scurve_thresholds(DATA_DIR, settings=...)` |
| **`injection.py`** | Fits each pixel's ToT spectrum at every Vh with a Gaussian, then fits mean ToT vs. Vh with `curved_fit` (a, b, c free). The **threshold is fixed to the S-curve threshold**. Results are cached in `sparcCache/`. | `load_calibration()`, `tot_to_vh(...)` |
| **`iron55.py`** | Fits the Fe-55 peak (double Gaussian, K-α + K-β) in each pixel's ToT spectrum. | `fit_all_pixels(load_hits())` |
| **`calibrator.py`** | Combines the three scripts above: converts the iron ToT to Vh, fits Vh = Q / C to get each pixel's **capacitance C**, and builds the ToT → charge conversion. Writes `calibration_scurve_<settings>.csv` and plots the calibrated spectra in electrons. | — |

## Supporting files

- **`chips.py`**: the single place to choose the chip (`CHIP`) and its settings, data paths and plot ranges.
- **`sparc_analyzer.py`**: decodes one raw file into hits and ToT, with a cache in `sparcCache/decoded`.
- **`injection_chargeup.py`**: Otsu-based cut that separates the charge-up and discharge peaks in a ToT spectrum.
- **`fit_summary.py`**: prints how many pixels passed each calibration step, and why the rest failed.
- **`plot_style.py`**: the shared look of all plots.
- **`compare_vcasb.py`**: threshold and noise in electrons for vcasb 250 vs. 300.
- **`compare_threshold.py`**: compares fitted and S-curve-fixed thresholds in the ToT vs. Vh fit.
