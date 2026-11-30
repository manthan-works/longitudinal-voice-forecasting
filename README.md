# Longitudinal voice forecasting

Can ten seconds of speech predict how a person’s pitch will change five years later? The notebook compares age and acoustic baselines with a frozen WavLM representation and an exploratory LoRA model. It produces speaker-level error estimates, prediction intervals, figures and a paper draft. [Open the research notebook](voice_forecasting.ipynb)

## Run on Kaggle

1. Import the notebook into a private Kaggle notebook. Select **GPU T4 ×2**, enable Internet and start a fresh session.
2. Attach a Kaggle Secret named `HF_TOKEN` from the Hugging Face account approved for [VoxKnesset](https://huggingface.co/datasets/ivrit-ai/VoxKnesset).
3. Leave `MODE = 'auto'` and `VOX_STORAGE = 'stream'`. Choose **Run All**. For a metadata-only pass, use `MODE = 'audit'`. To test the neural pipeline using generated recordings and a small random encoder, use `MODE = 'lora-demo'`.

In the default Kaggle run, the paper is written to `/kaggle/working/voice-forecast/real-lora/report/paper.md`. The primary comparison is the change in five-year pitch forecast error when frozen speech embeddings are added. The saved notebook outputs illustrate the synthetic experiment.

## Check a run

| Question | Where to look |
|---|---|
| Which recordings were linked to a speaker? | `knesset/speaker_id_summary.json` gives aggregate counts. The private `knesset/speaker_id_audit.csv` records the raw ID, normalized ID, filename tokens and exclusion reason. |
| How many speakers can be evaluated? | `knesset/counts.csv` gives metadata eligibility by split and horizon. `report/cohort_flow.csv` includes exclusions after the recordings are read. |
| Which GPU processed each stage? | Metadata, decoding, Praat and statistical regression use CPU. WavLM reports the number of clips processed on each device in the cell output and in `knesset/development/compute.json` and `knesset/heldout/compute.json`. LoRA writes the training counts by device for each epoch to `knesset/lora-history.csv` when it fits. |
| What do the scores mean? | `report/metrics.csv` gives error, interval coverage and width. `report/paired.csv` gives the paired D minus C error difference and bootstrap interval. A negative difference favours adding embeddings. |

A resumed extraction can reuse completed measurements from the same pinned Hub release. Zero new encoder calls are expected when every embedding is cached. Insufficient eligible training or validation speakers produce a feasibility report. Keep recordings, caches, per-speaker tables and fitted weights private.
