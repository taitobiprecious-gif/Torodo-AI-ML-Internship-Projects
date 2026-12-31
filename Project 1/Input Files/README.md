# Task 2: Loom Fault Classifier from Vibration Data

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

**Field:** AI & Machine Learning · **Level:** Foundation · **Time:** about 13 hours
**Organisation:** Tantuvi Textiles (fictional), a power-loom weaving mill in Ichalkaranji, Maharashtra

## The situation

Tantuvi Textiles runs about 40 power looms in three weaving halls. When a loom breaks down mid-shift, a whole warp beam can be spoiled. The maintenance team wants early warnings it can trust.

The mill's current loom-health model only sees a few summary numbers. For the next version, the maintenance engineer wants to learn which features to compute from **raw** vibration. So in September 2026 a technician walked a round every few days with a handheld logger, across 24 looms (8 in each hall). At each loom they took a 2-second recording and wrote down the loom's condition. You now have that survey: 223 WAV files and a log sheet.

The maintenance engineer asks you for three things:

1. A clean, trustworthy table of features, one row per usable recording.
2. A first model that tells the four conditions apart.
3. An honest estimate of how well that model will do on a loom it has **never heard before**.

The third point matters most. The mill will put the model on looms that were not in this survey.

## What is in the kit

| File | What it is |
| --- | --- |
| `README.md` | This brief. |
| `field-notes.md` | How the logger works, what each fault looks and sounds like, and the rules for which recordings to use. Read it first. |
| `loom_recordings_sep2026.csv` | The technician's log sheet. Columns: `recording_id`, `file`, `loom_id`, `hall`, `recorded_on`, `recorded_at`, `technician_label`, `note`. |
| `wav/` | The recordings. Mono, 16-bit, 2 seconds each. Counts, not g: see `field-notes.md`. |
| `starter/loom_vibration_starter.ipynb` | A starter notebook. It has a loader written by the engineer, a plotting helper and empty TODO cells. Runs in Jupyter or Google Colab. |

The log sheet and the files came straight off the shop floor. Expect mess. Finding it is part of the job.

## What to do

1. **Read** `field-notes.md`. Open the starter notebook and read the loader line by line. Check its assumptions against the WAV headers before you use it.
2. **Audit the data.** Apply the rules in `field-notes.md`, in order. Map every label spelling to one of `normal`, `bearing_wear`, `belt_slip`, `misalignment`. Write every dropped or fixed recording, with the reason, in `cleaning_log.md`.
3. **Look before you compute.** Plot the waveform and spectrum of at least one recording per condition. Write two sentences on what differs.
4. **Build features.** Write functions that compute, for each usable recording, at least:
   - `rms_g`, `peak_g`, `crest_factor` (peak divided by RMS), `kurtosis`
   - `running_speed_hz`: the frequency of the strongest spectral peak between 5 and 40 Hz
   - `spectral_centroid_hz`
   - energy share in four bands: 0-50, 50-200, 200-500 and 500-1000 Hz (each band's energy divided by total energy)
   - at least **two more features of your own**, each with a one-line reason
   
   Test each function on a sine wave with a known answer first. Save `features.csv` with `recording_id`, `loom_id`, `hall`, `sample_rate_hz`, `label` and your features.
5. **Train and validate.** Use scikit-learn. Use one model for everything below. A random forest is a fine choice.
   - Baseline: a model that always predicts the most common label.
   - Scheme A: 5-fold cross-validation with shuffled rows (`StratifiedKFold`, `shuffle=True`, `random_state=42`).
   - Scheme B: cross-validation that keeps every loom's recordings together in one fold (`GroupKFold` with `n_splits=4`, groups = `loom_id`).
   
   Report **macro-F1** (mean and spread across folds) for the baseline, Scheme A and Scheme B. Plot a confusion matrix from Scheme B predictions.
6. **Predict the uninspected recordings.** Train your final model on all usable recordings. Predict the condition of every recording that had no label (rule 4). Save `uninspected_predictions.csv` with `recording_id`, `predicted_label` and the model's probability for that label.
7. **Write it up** in your repository README (400 words or fewer):
   - your results table (baseline, Scheme A, Scheme B)
   - which three features matter most, and why that makes physical sense
   - why Scheme A and Scheme B give different numbers, and which one the engineer should believe
   - which conditions get confused, and one idea to fix it
   - one limitation of this survey

## What to hand in

One **public GitHub repository** that contains:

- your notebook (`.ipynb`) saved **with all outputs visible**
- `features.csv`
- `cleaning_log.md`
- `uninspected_predictions.csv`
- `README.md` with your results table and write-up

You do not need to commit the WAV files.

## Also part of this project: Listen to the mistakes

Take 15 recordings that your model got wrong. If there are fewer, take all of them and add the ones where it was least sure. Look at each signal and its spectrum, and write down in a few words what you see and why the model may have failed. Sort the reasons into groups.

- **Hand in:** error_review.md with one line for each of the 15 recordings and the groups
- **Your reviewer checks:** Each line refers to something that can be seen in the signal, and the note names the group that should be solved first.

## How to submit

1. Make the repository public. Open the link in a private browser window to check it works without logging in.
2. Paste the repository link (for example `https://github.com/your-name/loom-vibration-faults`) into the Task 2 box on your Torodo dashboard.
3. Do not change the repository after you submit until your review is complete. A person reviews every submission within 24 hours.

## How your work is checked

A reviewer will check that:

- The repository is public and has every file listed above. The notebook shows its outputs.
- `cleaning_log.md` names each dropped recording and the rule that dropped it. No usable recording is dropped, and no bad one is kept.
- `features.csv` has one row per usable recording, the four labels only, and every required feature column.
- `running_speed_hz` is close to 10 Hz for normal recordings in **every** hall. (If it is not, check your loader.)
- The README reports macro-F1 for the baseline, Scheme A and Scheme B, with Scheme B using groups by `loom_id`, plus a confusion matrix.
- The write-up explains the gap between Scheme A and Scheme B in your own words.
- `uninspected_predictions.csv` covers every unlabelled recording.

## Check yourself before you submit

- Did you read the sample rate from each WAV header instead of assuming it?
- Could the same loom appear in both the training and test folds of Scheme B? (It should not.)
- How many rows does `features.csv` have, and can you explain every recording that is missing from it?
- Is your Scheme B score lower than Scheme A? Can you say why in one sentence?
- Do your own two features have a reason, not just a name?
- Would a maintenance engineer with no ML background understand your README?

## Tools

Python 3 with numpy, pandas, scikit-learn and matplotlib. Jupyter or Google Colab (free). Python's built-in `wave` module reads the files. `scipy` is optional. Git and a free GitHub account.

---

**Data notice:** all data is synthetic and created for Torodo. Tantuvi Textiles is fictional. The recordings were generated by a computer model, not taken from real looms. Do not use this model to make safety decisions about real machines.
