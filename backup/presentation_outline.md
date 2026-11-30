# Presentation outline (target 20 minutes, hard limit 22)

Record your screen with `workbook.html` open and scroll through it as you talk. Use these as notes and say them in your own words. Graders follow along in the notebook, so always say which section you are in.

Every number below is taken from the notebook outputs. If you quote a number, quote it from the screen.

## 0. Opening (30 s)
Screen: title and table of contents

* Task: given the ordered list of books a Goodreads user has interacted with, predict the next one.
* Data: the Goodreads sample from Assignment 1 (2.55 million interactions, 86,786 users, 232,427 books).
* Headline: our combined model reaches NDCG@10 of about 0.56 on test, against 0.41 for BPR, the course baseline.

## 1. Predictive task (3 min)
Screen: Section 0 split, then Section 1

* Split: for each user, the last book is the test target, the second to last is the validation target, the rest is history. Same protocol as SASRec.
* Show the example cell: one user's history, the true next book, and the negatives it is ranked against.
* Metrics table: pairwise accuracy (chance 0.5), HR@10 (is it in the top 10 of 100 candidates), NDCG@10 (primary metric, rewards ranking it higher), MRR.
* Why popularity-weighted negatives: with uniform negatives, recommending bestsellers looks great. Our negatives are as popular as real books, so the model has to actually tell them apart.
* Baselines: popularity, Markov transitions, BPR.
* Validity: models only see interactions before the target, all tuning on validation, same candidates for every model. Read the three limitations out loud (sampled metrics, per-user split, about 4% of targets unseen).

## 2. Exploratory analysis (4 min)
Screen: Section 2

* Source: UCSD Book Graph by Wan and McAuley, scraped from public Goodreads shelves in late 2017, IDs anonymized. Our file is the course's sample: user, item, timestamp, rating.
* Summary table and the three plots:
  * very sparse (0.013% of user-book pairs observed), median user has 12 books
  * long tail: top 1% of books get 44% of interactions, 38% of books appear once
  * ratings are mostly 4 and 5 stars, so we treat every interaction as implicit feedback
* Timestamps: ordering is reliable (file already sorted per user, 57 ties, 468 invalid timestamps out of 2.5 million). Median gap between books is 9 days.
* Preprocessing: sort, split, no filtering. About 3.8% of targets are books never seen in the history.
* The key table ("Does order matter? Does timing matter?"):
  * order: for 27.6% of users someone else went from the same last book to the true next book, against 6.6% for a random book of similar popularity
  * but the most common successor is right only 7.7% of the time
  * timing: the true next book is typically read 0.86 years from the user's last activity, against 2.32 years for a random book
* Conclusion of the section: we need taste, order and timing together.

## 3. Modeling (6 min)
Screen: Section 3

* Formulation: input is a (user, candidate book) pair, output is a score, models are trained to rank the chosen book above others.
* Popularity and Markov classes: show the code briefly. Popularity is near chance (0.525 pairwise accuracy), which is what our negatives were designed to do.
* BPR: one vector per user and book, trained on (user, read book, unread book) triples. Tuning table: 32 to 128 factors improves, 256 adds about 0.002 for 50% more time, so we chose 128. Test NDCG@10 0.410.
* Combined model: BPR knows who you are, transitions know what you just read. A gradient boosted classifier combines the BPR score with transition, timing, popularity and user features. Walk through the feature table.
* Leakage: the classifier is trained one step back in time. Remove each user's last history book, build features from the rest, use the removed book as the label. It never sees a validation or test target.
* Importance plot and ablation table: taste first (removing BPR costs 0.13), timing second (0.06), order third (0.03).
* Read the two caveats: the unseen-book shortcut, and timing features using later interactions of other users (without timing the model still gets about 0.50).
* Trade-off table: simple models are fast and transparent but weak, BPR is strong but ignores order and time, the combined model is best but has more moving parts.

## 4. Evaluation (4.5 min)
Screen: Section 4

* Results table and bar chart: combined beats everything on every metric. Test NDCG@10: 0.068, 0.197, 0.410, 0.559.
* Why several metrics: popularity vs Markov differ little in pairwise accuracy but a lot in HR@10.
* Validation vs test: every model moves by less than 0.01 and the ordering is the same, so no sign of overfitting to validation.
* Breakdown by user history: the gain grows from 0.10 (1 to 10 books) to 0.27 (51 or more).
* Breakdown by book popularity: gains in every group, largest for rare books.
* Bootstrap: gain of 0.149 NDCG@10 with 95% interval 0.144 to 0.154.
* Sensitivity check (important, say it clearly): 3.8% of targets are unseen books, and the combined model gets all of them right because the target is the only unseen candidate. That is a quirk of the candidate sampling. Removing those users, the gain is still 0.115 (0.542 against 0.426).

## 5. Related work and conclusion (2.5 min)
Screen: Section 5, then Section 6

* Dataset: introduced by Wan and McAuley (RecSys 2018) for a different task (behavior chains: shelve, read, rate, recommend).
* Task: BPR (taste), FPMC (taste + order), SASRec (self-attention over the sequence), TiSASRec (adds time intervals).
* Comparison table: same direction as the literature (adding order to taste helps). Absolute numbers are not comparable because our negatives are popularity-weighted: popularity gets HR@10 0.14 here against 0.40 in the SASRec paper.
* One difference: our Markov baseline is much weaker than BPR, while in the paper the factorized Markov chain beats BPR. Ours uses raw counts and 72% of needed transitions were never observed.
* Conclusion: taste first, then timing, then order. Honest gain over BPR is about 0.115 to 0.149 NDCG@10. Limitations and next steps from Section 6.

## Recording tips
* Use your real voice. The professor said AI voices tend to get lower peer grades.
* Zoom the browser to about 125% so text is readable in the video.
* Export as mp4 (Zoom recording works). Upload to Google Drive, set "Anyone with the link", and send the link to Woosik.
