# Threshold Studio

Choose a classifier cutoff by comparing false positive and missed detection costs.

**CLASSIFICATION** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Threshold-Studio/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

First line = false positive cost, false negative cost. Then one score, actual label (0 or 1) per row.

```text
1,5
0.93,1
0.82,0
0.78,1
0.65,1
0.53,0
0.34,1
0.23,0
0.12,0
```

## Design and trade-offs

Sort scores once and sweep tied scores together. Each bar shows cost relative to the worst candidate. Ties favor fewer alerts. Tune on validation data and measure final performance on a separate test set.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| 1,2<br>0.4,1 | Score ≥ 0.4 |
| 1,1<br>0.5,0<br>0.5,1 | No alerts |
| 1,2<br>2,1 | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
