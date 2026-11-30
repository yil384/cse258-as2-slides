# AS2 presentation: the script

This is the script for our ~20-minute video, one part per presenter. It is generated from the notes inside `slides.html` (`python scripts/build_script.py`), so the deck and this file always match.

**How to use it**

- The words are kept simple on purpose. Read your part out loud 2–3 times with a timer until you can say it without reading every word. Changing words is fine, and even better: the rubric gives 1/5 to a talk that "seems to be automatically generated", so it should sound like you, not like someone reading.
- **[CLICK]** = press → once (the next box appears). **▶** = click the **▶ Notebook §x** badge on the slide (or the ▶ cue in the presenter window): the notebook opens at that section in the same window. **◀** = click **◀ Back to slides** (or press Esc) to return to the same slide. "optional" ones can be skipped if you are short on time.
- While recording, press **P** in the slides to open the presenter window (script, next slide, timers). In Zoom, share only the slides window, so the script stays off the video.
- The spoken time below assumes about 130 words per minute. Notebook switches add some seconds.

| Part | Who | Slides | Notebook | Target | Script length |
|---|---|---|---|---|---|
| 1 · Task and data | Zhuo Chen | 1–8 | Sections 1–2 | ~5.5 min | 732 words ≈ 5:38 |
| 2 · Models | Xinwei Qiang | 9–14 | Section 3 | ~5 min | 588 words ≈ 4:31 |
| 3 · Evaluation and results | Yichen Lin | 15–22 | Section 4 | ~6 min | 823 words ≈ 6:20 |
| 4 · Related work and conclusions | Lingyi Kong | 23–27 | Sections 5–6 | ~3.5 min | 458 words ≈ 3:31 |
| | | | | **~20 min** | **2601 words ≈ 20:00** |

---

## Zhuo Chen: task and data (slides 1–8, ~5.5 min)

> 中文要点：讲清楚要预测什么、怎么评估（全量排序）、九个模型的对比框架；再讲两个数据集、预处理（和公开文件逐条一致）、数据特点（Beauty 很稀疏），最后引出"同一天内的顺序其实是文件顺序"这个隐藏问题。

**Slide 1: Title (~30 s)**

Hi everyone. We are Zhuo Chen, Xinwei Qiang, Yichen Lin and Lingyi Kong.

Our question is simple: when a recommender predicts what you do next, does the **order** of your past actions matter?

We study it on Steam games and Amazon Beauty products. All our code is in our notebook, workbook.html, and we will switch to it a few times.

**Slide 2: Four questions (~35 s)**

Four questions guide the talk.

Q1: do models that use order beat the simple models from class?

Q2: how much does SASRec's training loss matter?

Q3: we add item information, like brand or game tags. Does it help, and for which items?

Q4: how real is the order signal?

I cover the task and the data, Xinwei Qiang the models, Yichen Lin the results, and Lingyi Kong related work and our answers.

**Slide 3: The task (~55 s)**

For each user, we have their history in time order, and we predict the next item. The model scores every item, and we recommend the top 10.

As in the SASRec paper, the last item of each user is for testing, the one before it is for validation, and the rest is for training.

HR at 10 asks: is the test item in the top 10? NDCG at 10, our main metric, also gives more credit for a higher position.

**[CLICK]** We rank the test item against **all** items. This is called full ranking. Many papers use only 100 random items. That is much easier, and in Part 3 we show it can change the conclusions.

**Slide 4: Models and validity checks (~50 s)**

We compare nine models, placed on two axes.

Left to right is how much history a model uses. Popularity, item-KNN and BPR ignore order. The Markov chain and FPMC see only the last item. GRU4Rec and SASRec read the whole history. That is question 1.

Top to bottom is how a model is trained. Counting needs no training. BPR, FPMC and the original SASRec learn from one random negative. GRU4Rec, SASRec with CE and our model compare the true item with all items. That is question 2.

To trust our numbers, we choose every setting on validation data, and we use three seeds and significance tests.

**Slide 5: Two datasets (~30 s)**

Steam was released with the SASRec paper: 7.8 million reviews from 2010 to 2018, plus game information like genres, tags and price. We treat a review as a sign that the user played the game.

Amazon Beauty has about 2 million ratings, plus brand, categories and price. A rating is our sign that the user bought the product.

We drop Amazon's "also bought" lists, because they could leak future information.

**Slide 6: Pre-processing (~35 s)**

We rebuilt the exact benchmark files from the raw data: the same filter, the same ids, and the same order.

The filter keeps users and items with at least five interactions. The chart shows what survives: about half of Steam's interactions, but only a fifth of Beauty's, and only 4 percent of Beauty users.

In the end, every user sequence matches the released files, on both datasets. So our numbers compare directly with published ones.

**Slide 7: Exploratory analysis (~60 s)**

The two datasets are very different.

On the left: on Steam, the top 1 percent of games get 29 percent of all interactions. Beauty is spread over many more products.

On the right: two thirds of Beauty products have fewer than five interactions. On Steam, less than 8 percent. A Steam game has 282 interactions on average, a Beauty product only about 7. And almost 10 percent of Beauty test items never appear in training.

**▶ click: notebook §2.3** The green box lists the outputs: a summary table, then plots of history lengths, popularity, activity over time and time gaps. **◀ back to the slides**

So on Beauty, many item embeddings will be poorly trained. That is why we add metadata: a rare product can borrow from products of the same brand or category.

**Slide 8: A hidden artifact: same-day order (~50 s)**

We also found a hidden problem. Timestamps only have the day, not the hour.

On Beauty, 83 percent of users have two or more items on the same day. Inside a day, the order is always increasing item id. That is just the order of the raw file.

For 45 percent of Beauty users, the test item and the validation item are on the same day. So the "next" item is chosen by the file, not by the user. On Steam, this is much rarer.

**▶ optional: notebook §2.5** The notebook shows one real user like this.

Yichen Lin will show what happens when we remove it. Now Xinwei Qiang explains our models.

## Xinwei Qiang: models (slides 9–14, ~5 min)

> 中文要点：讲三种训练损失（BPR / BCE / CE）、我们的模型（SASRec + 商品元数据）、各模型优缺点和参数量，然后切到 notebook §3.2 讲代码，最后讲调参、训练成本和训练曲线。

**Slide 9: One problem, three training losses (~50 s)**

Thanks. All our models solve one problem: score every item. Items the user already has are removed, and the sequence models read the last 50 items.

They differ in how they are trained. BPR, from class, compares one true item with one random item.

The original SASRec uses BCE with one random negative: it pushes the true item up and one random item down.

Full cross-entropy, or CE, compares the true item with **all** items at once, with a softmax. So every item gets a signal at every step. GRU4Rec, SASRec with CE, and our model use CE.

Popularity, item-KNN and the Markov chain just count.

**Slide 10: Our model (~45 s)**

Here is our model. SASRec gives every item an ID embedding. We add the item's metadata.

Each item has tokens, like its brand, category or game tags. We average their embeddings, pass the result through a small linear layer, and add it to the ID embedding.

The rest is standard SASRec: two causal self-attention blocks, and the same item table for the input and the output.

Why should this help? A rare product has a weak ID embedding. But it shares its brand and category with other products, so it can borrow their information.

**Slide 11: Trade-offs (~40 s)**

Each family has strengths and weaknesses. Three points.

First, counting models need no training and are easy to explain, but they ignore order. The Markov chain and FPMC see only the last item.

Second, SASRec reads the whole history with attention, but how well it learns depends on the loss.

Third, size. BPR-MF and FPMC are the biggest, with over 200 million parameters, because they store one vector per user. Our model has 34 million. Its costs: more parameters than SASRec, slower training, and it needs side information.

**Slide 12: Code walkthrough (~60 s)**

Now let me show the code. **▶ click: notebook §3.2**

The green box lists four short cells. Cell 1 is item_table. This is our metadata fusion. It is literally the ID embedding plus a projection of the averaged token embeddings. The padding item stays zero.

Cell 2 is the attention. It is causal, so a position cannot see the future, and padding is masked.

Cell 3 is seq_loss. This one if-statement is question 2: CE uses all items, BCE uses one random negative.

Cell 4, fit_neural, does early stopping on validation NDCG at 10. We also use deterministic GPU kernels, so a re-run gives exactly the same numbers.

We also tried two tricks for unseen items. Both were worse on validation, so they are not in the final model. **◀ back to the slides**

**Slide 13: Tuning and cost (~40 s)**

How did we tune? This chart shows every setting we tried on Beauty. Each ring is one setting; the filled dot is the one we kept.

We tune each family on validation NDCG at 10 with one seed. If the best value is at the edge of the grid, we widen the grid. Then we retrain the best setting with two more seeds.

On the right is the cost. CE needs far fewer epochs than BCE: 15 instead of 187. So on Beauty, CE trains about 6.6 times faster.

**Slide 14: Learning curves (~40 s)**

These are the training curves of the selected settings. The dot marks the best epoch, which early stopping keeps.

SASRec with CE, in dark blue, peaks after only 16 to 18 epochs.

SASRec with BCE, in grey, learns slowly. On Beauty it needs 215 epochs, and still reaches only about half of CE's score. One random negative is a weak signal.

Our model, in teal, keeps improving until epoch 32, and ends highest on both datasets.

Now Yichen Lin will show the results.

## Yichen Lin: evaluation and results (slides 15–22, ~6 min)

> 中文要点：先讲指标和 sanity check（切 notebook §4.2），再讲主结果、显著性检验、"是不是只因为模型更大"、准确率和覆盖率的取舍，最后三个稳健性检查：抽样指标会改变结论、去掉同日顺序伪影后重训、元数据对冷门商品帮助最大。

**Slide 15: Metrics and a sanity check (~75 s)**

Thanks. First, what do we measure? Users see a short list, so we use top-10 metrics over the full catalogue. With 100 random negatives, even a random ranker gets HR at 10 of about 0.1. With full ranking, it gets less than 0.001.

HR and NDCG can disagree: on Beauty, GRU4Rec finds the test item more often than FPMC, but ranks it lower. Users read from the top, so we select on NDCG. We skip AUC, because it rewards changes deep in the list that no user sees.

**▶ click: notebook §4.2** Here is our evaluation code, two short cells. Cell 1, rank_counts, counts the items that score higher than the test item, and the ties, with the user's own items removed. Cell 2, expected_metrics, gives ties their expected value, so no model gets free credit. **◀ back to the slides**

Sanity check: our popularity baseline under the paper's protocol gives 0.7171 on Steam, versus 0.7172 in the paper, and 0.4005 versus 0.4003 on Beauty. So our protocol matches.

**Slide 16: Main results (~40 s)**

Here are the main results: NDCG at 10 on the test set, averaged over three seeds.

Our model, in teal, is best on both datasets. SASRec with CE, in dark blue, is second.

**[CLICK]** Two more things stand out. First, the original SASRec with BCE is worse than GRU4Rec. On Beauty it is even worse than a simple Markov chain. So the loss really matters.

**[CLICK]** Second, item-KNN beats the Markov models on Steam, but on Beauty it's the opposite. Different datasets reward different signals.

**Slide 17: Are the differences real? (~45 s)**

Are these differences real? We use a paired bootstrap over test users.

Each row compares two models: the dot is the difference in NDCG at 10, and the line is its 95 percent interval. The intervals are so narrow that they hide behind the dots. None crosses zero, and all 12 tests survive a Bonferroni correction.

Our model beats SASRec with CE by 12 percent on Beauty and 3 percent on Steam.

Per user, the two models mostly tie, because neither finds the item. Our gain comes from more users helped than hurt.

**Slide 18: Is it just a bigger model? (~50 s)**

Is the gain just a bigger model? We trained SASRec with CE with and without metadata, with exactly the same settings. Dark blue is without, teal is with.

On Beauty, metadata wins all 8 settings. At the largest size, the model without metadata does not train at all, maybe because of our fixed learning rate. At the smaller sizes, metadata still wins by 3 to 20 percent.

On Steam, it wins 6 of 8. The gain is smaller, because Steam games have many interactions. Both selected Steam models use size 128, so metadata adds only 14 percent parameters, for a 3 percent better test score.

**Slide 19: Accuracy vs. coverage (~40 s)**

Accuracy is not the only goal. This chart puts accuracy on the y-axis, and coverage on the x-axis: how many different items appear in anyone's top 10.

Item-KNN, in khaki, covers the most items, and it is the only model not tied to popular items. But it is much less accurate.

Our model, in teal, is the most accurate. On Steam it also covers more items than SASRec, but on Beauty fewer. A shop that wants discovery would add a diversity term.

**Slide 20: Sampled metrics change conclusions (~45 s)**

Now question 4. Does the protocol change our conclusions?

Each line is one model's rank: full ranking on the left, 100 random negatives in the middle, and 100 popular negatives on the right.

On Steam, the lines are almost flat. On Beauty, they cross a lot. BPR-MF jumps from 8th to 2nd, and SASRec with CE falls from 2nd to 5th. Kendall's tau is only 0.11.

It even flips question 2: with 100 random negatives, SASRec with BCE beats SASRec with CE on both datasets. That is why all our claims use full ranking.

**Slide 21: Removing the same-day artifact (~40 s)**

Next, the same-day artifact. We shuffled the items inside each day, and retrained all nine models.

On Steam, every model moves by only 2 to 4 percent.

On Beauty, the Markov chain loses 26 percent, and FPMC 12. Part of their strength was the file order.

Popularity and BPR-MF go up, because the shuffle changes the test item for 29 percent of Beauty users, to more popular items.

For users whose test item did not change, every sequence model loses, and ours loses the least, 5 percent. **▶ optional: notebook §4.7 (c)**

**Slide 22: Who benefits? (~55 s)**

Who benefits from metadata? We group Beauty test users by how often their test item appears in training, over three seeds.

For items seen only 1 to 5 times, our model is 67 percent better than SASRec. The gain shrinks for more popular items, and for the most popular it is slightly negative. Items never seen in training score zero for every model.

On the right, we shuffle each test history. All models drop, more on Beauty than on Steam, so they really use order. Shuffling the order of the days hurts much more than shuffling within a day, so most of the signal is real time order.

Now Lingyi Kong will connect this to related work.

## Lingyi Kong: related work and conclusions (slides 23–27, ~3.5 min)

> 中文要点：讲前人工作和我们的关系、我们的数字和已发表数字的对比、为什么简单融合在我们的数据上有效，最后回答四个问题并说明局限。

**Slide 23: Prior work (~45 s)**

Thanks. Let me place our work in the literature.

Methods moved from order-free models, like item-to-item filtering and BPR, to Markov models like FPMC, and then to neural sequence models like GRU4Rec, SASRec and BERT4Rec.

Three recent threads matter for us. The loss: full-softmax CE beats one-negative BCE. Side information: FDSA, S3-Rec and DIF-SR add item features. And evaluation: sampled metrics can mislead, and many datasets are less sequential than they look. That is our question 4.

One warning: "Beauty" and "Steam" are different files in different papers, so we only compare numbers with papers that use the same files as us.

**Slide 24: Our numbers vs published numbers (~55 s)**

Here are our numbers next to published ones, on the same files.

The charts show full-ranking NDCG at 10. Grey rings are from Yue and colleagues, 2024; dots are ours. Each of our models is above its published version, and our SASRec with CE is even above their best model, LRURec. One likely reason: they use one small size for every model, and we tuned ours. So our baselines are strong.

Under the SASRec paper's own protocol, our Steam number is close. On Beauty we are about 7 percent lower, and the notebook discusses why.

The gain from BCE to CE, and how much sampled metrics reorder models, go in the same direction as earlier papers.

**Slide 25: Why simple fusion helps here (~40 s)**

Earlier papers, S3-Rec and DIF-SR, found no clear gain from simple feature fusion on Beauty. So why do we see one?

A likely reason is the data filter. They use an iterative 5-core filter. It keeps only about 12 thousand items, each seen at least five times. Our version keeps 57 thousand items, and two thirds of them are rare. That is where our gain is largest.

But rarity is not the whole story. On items seen more than five times, we still gain 8 percent.

**Slide 26: Conclusions (~50 s)**

To wrap up, here are our answers.

**[CLICK]** Q1: yes. SASRec with CE beats the best classical model, item-KNN, by 31 percent on Steam and 76 percent on Beauty.

**[CLICK]** Q2: the loss matters more than the architecture. CE beats BCE by 18 and 85 percent.

**[CLICK]** Q3: metadata helps, by 3 percent on Steam and 12 percent on Beauty, and most for rarely seen items.

**[CLICK]** Q4: measure carefully. Sampled metrics can reorder models, and part of Beauty's order is just file order.

So, does order matter? Yes, much more on Beauty than on Steam, and most of it is real time order. But you need to measure it carefully.

**Slide 27: Limitations and thanks (~20 s)**

Our work has limits. Leave-one-out testing ignores the global timeline. We tuned on one seed with one learning rate, and the same-day retraining is a single run. We did not try BERT4Rec. And metadata cannot help items that were never seen in training.

Thank you for watching!

## Questions we expect (backup slide, not part of the talk)

Anyone can answer. Short and honest is best.

- **Why not just use the paper's sampled metric?** It inflates scores (a random ranker gets HR@10 ≈ 0.1), reorders models (τ = 0.11 on Beauty), and even flips Q2: with 100 random negatives SASRec (BCE) beats SASRec (CE).
- **Is the metadata gain just a bigger model?** No: at identical hyper-parameters it wins 8 of 8 on Beauty (+3% to +20% at d ≤ 256) and 6 of 8 on Steam; both selected Steam models use d = 128.
- **Why is the Steam gain small?** Steam is dense (≈ 282 interactions per game), so ID embeddings are already well trained. Metadata helps where data is scarce.
- **Why does Popularity go up after the shuffle?** It ignores order, so only the targets changed: the shuffle changes 29% of Beauty test targets, and the new ones are more popular (mean training count 23.0 → 26.5; never-seen 9.6% → 7.2%; §4.7 (c)).
