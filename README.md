# Next Book Prediction on Goodreads

CSE 158 (Fall 2026) Assignment 2 · Woosik, Shriya, Chase, Aung

Given the ordered sequence of books a user has interacted with, predict which book they will interact with next.

## Contents

| File | What it is |
|---|---|
| `assignment2.ipynb` | Main notebook: shared data pipeline, EDA, models, evaluation, related work |
| `workbook.html` | HTML export of the executed notebook. This is the file we submit |
| `drafts/` | Each member's section draft before it was merged into the main notebook |
| `docs/FINAL_STEPS.md` | Steps for the video, the export and the submission |
| `tools/check_submission.py` | Pre-submission check for `workbook.html` and `video_url.txt` |
| `requirements.txt` | Python packages needed to run the notebook |

## Setup

1. Install packages: `pip install -r requirements.txt`
2. Put `task_5_train.csv` (from the CSE 158 Assignment 1 data) in this folder. Data files are not committed.
3. Run `assignment2.ipynb` top to bottom (about 15 minutes on a laptop).

## Notebook sections

| Section | What it covers |
|---|---|
| 0. Setup | Data loading, leave-last-out split, shared evaluation functions |
| 1. Predictive task | Task definition, metrics, baselines, validity checks |
| 2. Exploratory analysis | Data source, preprocessing, evidence that order and timing matter |
| 3. Modeling | Popularity, Markov transitions, tuned BPR, combined learning-to-rank model, ablation |
| 4. Evaluation | Results table, validation vs test, breakdowns, bootstrap intervals, sensitivity check |
| 5. Related work | Prior work on this dataset and task, comparison with published results |
| 6. Conclusion | Findings, limitations, next steps |

Sections 1 and 5 were written by Shriya, Section 2 by Chase, Section 3 by Woosik and Section 4 by Aung. The original drafts are in `drafts/`.

## Results (test target)

| Model | Pairwise accuracy | HR@10 | NDCG@10 |
|---|---|---|---|
| Popularity | 0.525 | 0.142 | 0.068 |
| Markov transition | 0.577 | 0.274 | 0.197 |
| BPR (tuned: 128 factors, reg 0.01) | 0.857 | 0.642 | 0.410 |
| Combined (learning to rank) | 0.921 | 0.757 | 0.559 |

With targets that never appear in the history removed, NDCG@10 is 0.427 for BPR and 0.542 for the combined model.
BPR training is multi-threaded, so a rerun changes the third or fourth decimal place.

## Submission

See `docs/FINAL_STEPS.md` for merging the video, exporting `workbook.html`, and the pre-submission check (`tools/check_submission.py`).

## Working together

* Pull before you start: `git pull`
* Edit only your own section, then commit and push
* Clear large outputs if the notebook gets too big (`Kernel > Restart & Clear Output`), and rerun before the final export
