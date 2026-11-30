# VoxKnesset figures from the completed Kaggle run

These figures use published aggregate tables from the five-year Hebrew study. MAE, interval widths and paired estimates retain the rounding in the saved report. Models A–E were evaluated in this run. Models F and G were introduced afterward. [Original notebook and paper draft](https://github.com/manthan-works/longitudinal-voice-forecasting/blob/b1447dbbe07ceddb0a3f81971ab1dc318b3fe877/voice_forecasting.ipynb)

## Model comparison

Five-year pitch-change MAE on 28 held-out speakers. Points in panel b show paired differences. Lines give 95% speaker-bootstrap intervals where estimable. D − C is the primary contrast. Feature-engineering contrasts, when present, are exploratory.

[Vector PDF](01-model-comparison.pdf) · [360 dpi PNG](01-model-comparison.png)

## Interval reliability

Coverage and median full width of five-year split-conformal intervals on 28 held-out speakers. Calibration used 18 speakers. A wider interval can achieve high coverage while allowing a large range of outcomes.

[Vector PDF](02-interval-reliability.pdf) · [360 dpi PNG](02-interval-reliability.png)

## Horizon duration

MAE for the basic acoustics and frozen-WavLM models. Each duration comparison uses the same speakers. Horizon cohorts can differ. Tick labels show evaluated speakers.

[Vector PDF](03-horizon-duration.pdf) · [360 dpi PNG](03-horizon-duration.png)

## Cohort selection

Speaker counts at five years and ten seconds. Labels show model-ready / metadata-eligible / observed. The official test partition is held out during model fitting and calibration.

[Vector PDF](04-cohort-selection.pdf) · [360 dpi PNG](04-cohort-selection.png)
