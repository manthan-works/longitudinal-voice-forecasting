# Longitudinal voice forecasting

Can ten seconds of speech predict how a person’s pitch will change five years later? The notebook compares age and acoustic baselines with a frozen WavLM representation and an exploratory LoRA model. It produces speaker-level error estimates, prediction intervals, figures and a paper draft. [Open the research notebook](voice_forecasting.ipynb)

## Run on Kaggle

1. Import the notebook into a private Kaggle notebook. Select **GPU T4 ×2**, enable Internet and start a fresh session.
2. Attach a Kaggle Secret named `HF_TOKEN` from the Hugging Face account approved for VoxKnesset and grant this notebook access to the secret. [Dataset access](https://huggingface.co/datasets/ivrit-ai/VoxKnesset)
3. Leave `MODE = 'auto'` and `VOX_STORAGE = 'stream'`. Choose **Run All**. For a metadata-only pass, use `MODE = 'audit'`. To test the neural pipeline using generated recordings and a small random encoder, use `MODE = 'lora-demo'`.

The loader reads the official training and test Parquet shards directly. For a full local copy, set `VOX_STORAGE = 'download'` if there is enough disk space. To reuse a private dataset attached through Kaggle **Add Input**, set `PRIMARY_CONFIG = {'snapshot_dir': '/kaggle/input/.../<revision>'}` to the folder written by the downloader that contains `voice-release.json`. WavLM also needs access to its pretrained weights.

## From a recording to a forecast

1. **Create examples.** Keep each speaker in one partition. Use the earliest eligible ten-second enrollment excerpt to predict the change in typical pitch measured from later recording sessions. Shared sessions and duplicate audio are checked before scoring.
2. **Preprocess audio.** Decode and downmix to mono, resample to 16 kHz, and check for short clips, silence, clipping and sufficient voiced speech. Praat measures pitch. The notebook logs each excluded example and its reason privately.
3. **Engineer enrollment features.** The basic model uses pitch, pitch range, an envelope-peak rate, voiced fraction and RMS level. Model F adds pitch variability, short-term pitch movement, energy range, spectral centroid and frequency-band balance. Model G adds a frozen WavLM embedding to those predictors.
4. **Train and evaluate.** Training speakers fit the scalers, embedding PCA and regression models. Validation speakers select regression settings and the LoRA checkpoint. Calibration speakers set the prediction interval widths. The frozen models forecast pitch change for speakers in the official test split.

The default Kaggle report is `/kaggle/working/voice-forecast/engineered-v2/real-lora/report/paper.md`. Its figures include paired error differences, interval reliability, sensitivity to horizon and duration, cohort selection, prediction residuals and a training-feature correlation matrix when the required observations exist. Each figure has a caption, a vector PDF and a 360 dpi PNG.

## Completed real-data result

The saved Kaggle run used real Hebrew parliamentary recordings. At five years and ten seconds, 71 speakers supplied training data, 7 supplied validation data, 18 supplied calibration data, and 28 official test speakers contributed scores. Acoustic regression had a mean absolute error of 2.960 semitones. Adding frozen WavLM gave 2.973 semitones. The paired difference was +0.013 semitones (95% speaker-bootstrap interval −0.003 to +0.031). This result leaves the benefit of the embedding unresolved.

Four figures can be downloaded from that completed study. The notebook appendix preserves its paper draft. The feature-engineered models F and G were added after these results were available. A new real-data run produces their exploratory results. [Paper figures and captions](figures/voxknesset-b1447db/) · [Original Kaggle run](https://github.com/manthan-works/longitudinal-voice-forecasting/blob/b1447dbbe07ceddb0a3f81971ab1dc318b3fe877/voice_forecasting.ipynb)

## Check a run

| Question | Where to look |
|---|---|
| Which recordings were linked to a speaker? | `knesset/speaker_id_summary.json` gives aggregate counts. The private `knesset/speaker_id_audit.csv` records the raw ID, normalized ID, filename tokens and exclusion reason. |
| How many speakers can be evaluated? | `knesset/counts.csv` gives metadata eligibility by split and horizon. `report/cohort_flow.csv` includes exclusions after the recordings are read. |
| Which GPU processed each stage? | Metadata, decoding, Praat and statistical regression use CPU. WavLM reports the number of clips processed on each device in the cell output and in `knesset/development/compute.json` and `knesset/heldout/compute.json`. LoRA writes the training counts by device for each epoch to `knesset/lora-history.csv` when it fits. |
| What do the scores mean? | `report/metrics.csv` gives error, interval coverage and width. `report/paired.csv` gives the paired D minus C error difference and bootstrap interval. `report/feature-ablation.csv` gives paired differences for F minus C and G minus F. A negative difference favours the first model in each contrast. |

A resumed extraction can reuse completed measurements from the same pinned Hub release. Zero new encoder calls are expected when every embedding is cached. Insufficient eligible training or validation speakers produce a feasibility report. Keep recordings, caches, per-speaker tables and fitted weights private.
