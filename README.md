<h1 align="center">IoT Botnet Detection</h1>

<p align="center"><b>Can a small decision tree spot infected smart devices from their network traffic?</b></p>

<p align="center">
  <a href="#results"><img src="images/badges/research.svg" alt="Research: network security"></a>
  <a href="#run-it"><img src="images/badges/python.svg" alt="Python: 3.11+"></a>
  <a href="#how-it-works"><img src="images/badges/scikit-learn.svg" alt="scikit-learn: decision tree, K-Means"></a>
  <a href="https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot"><img src="images/badges/dataset.svg" alt="Dataset: N-BaIoT, 7M rows"></a>
</p>

<table align="center">
  <tr>
    <td align="center"><a href="https://github.com/pmogrelia"><img src="https://avatars.githubusercontent.com/u/65773563?s=144" width="64" height="64" alt="Paz Mogrelia on GitHub"><br><sub><b>Paz Mogrelia</b></sub></a></td>
    <td align="center"><a href="https://github.com/j6villanueva"><img src="https://avatars.githubusercontent.com/u/112349401?s=144" width="64" height="64" alt="Joshua on GitHub"><br><sub><b>Joshua</b></sub></a></td>
    <td align="center"><a href="https://github.com/j5995"><img src="https://avatars.githubusercontent.com/u/145726848?s=144" width="64" height="64" alt="Eric Wang on GitHub"><br><sub><b>Eric Wang</b></sub></a></td>
    <td align="center"><a href="https://github.com/mzaid03"><img src="https://avatars.githubusercontent.com/u/146398005?s=144" width="64" height="64" alt="Mohammed Zaid on GitHub"><br><sub><b>Mohammed Zaid</b></sub></a></td>
  </tr>
</table>

This decision tree separates normal traffic from Mirai and Gafgyt (BASHLITE) botnet attacks on nine IoT devices. It was trained and tested on [N-BaIoT](https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot), a public dataset of 7,062,606 traffic records.

The tree scores 99.94% accuracy on held-out rows and still works on devices it has never seen. It misses many attacks from a botnet it has never seen.

![Bar chart of attack rows caught by the decision tree: 99.9% on a random split, 99.8% on the hardest unseen device, 54.1% on Mirai when trained on Gafgyt, and 37.0% on Gafgyt when trained on Mirai](images/attacks-caught.png)

[Run it](#run-it) · [Notebook with all outputs](botnet_detection.ipynb) · [Team](#team)

## Results

Scores on 205,400 held-out rows, half benign and half attack:

| Model | Accuracy | Precision | Recall | False alarms | Missed attacks |
| --- | ---: | ---: | ---: | ---: | ---: |
| Decision tree | 99.94% | 99.99% | 99.89% | 15 | 117 |
| PCA + K-Means, fitted without labels | 76.12% | 99.79% | 52.35% | 114 | 48,933 |

The random split is the easy test, because rows from the same device and capture land in both halves. Two harder tests hold out a whole group:

| Held out of training | Attack rows caught |
| --- | --- |
| One device at a time | 99.77% to 99.97% across the nine devices |
| Mirai (trained on Gafgyt) | 54% median, 33% to 78% over ten seeds |
| Gafgyt (trained on Mirai) | 37% median, 20% to 38% over ten seeds |

Every number comes from [botnet_detection.ipynb](botnet_detection.ipynb), saved with its output.

## How it works

1. Load 89 capture files and drop 157,779 duplicate rows.
2. Undersample attacks, which outnumber benign rows 12 to 1, to 513,500 rows per class.
3. Split 80/20 and fit min-max scaling on the training rows only.
4. Train a decision tree limited to depth 6 on 115 traffic statistics, such as packet rate and size over five time windows.
5. For comparison, reduce the same features to 7 PCA components and split them into two K-Means clusters.

![Bar chart of dataset rows by traffic type after removing duplicates; benign traffic is 0.51 million of 6.90 million rows](images/traffic-mix.png)

## Limitations

- The tree is overfitted to known attacks. Its near-perfect score applies to the two botnets in the training data and does not transfer to new malware.
- Some channel jitter features contain raw capture times, and the tree splits on them. Without the 15 jitter features, accuracy is 99.81%.
- All traffic comes from one isolated lab network. The model has not been run on live traffic.

## Run it

You need Python 3.11 or later, about 16 GB of memory, 10 GB of disk space, and `unar` to open the dataset's RAR files (`brew install unar` or `apt install unar`).

```bash
git clone https://github.com/pmogrelia/ML-Detection-of-Botnet-Attacks.git
cd ML-Detection-of-Botnet-Attacks
pip install -r requirements.txt

curl -L -o n-baiot.zip "https://archive.ics.uci.edu/static/public/442/detection+of+iot+botnet+attacks+n+baiot.zip"
unzip n-baiot.zip -d data
for f in data/*/*.rar; do unar -D -o "${f%.rar}" "$f"; done

jupyter notebook botnet_detection.ipynb
```

Run all cells to reproduce the tables and both figures.

## Team

- **[Paz Mogrelia](https://github.com/pmogrelia):** data loading, preprocessing, decision tree, PCA and K-Means
- **[Joshua](https://github.com/j6villanueva):** model code, train/test split, evaluation on the full dataset, project coordination
- **[Eric Wang](https://github.com/j5995):** data exploration, figures, report
- **[Mohammed Zaid](https://github.com/mzaid03):** report

Dataset: Meidan et al., "N-BaIoT: Network-based Detection of IoT Botnet Attacks Using Deep Autoencoders", *IEEE Pervasive Computing*, 2018.
