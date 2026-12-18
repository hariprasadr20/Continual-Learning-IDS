# Continual Learning for Network Intrusion Detection under Recurring Concept Drift

## Overview

Network attack patterns do not always remain the same. An intrusion detection model trained on one type of attack may struggle when a different pattern appears. Updating the model can help it learn the new pattern, but it can also affect what the model learned earlier.

This project explores that problem using the CIC-IDS2017 dataset. It compares a static Random Forest model with two continual learning strategies: replay-based learning and recency-biased forgetting. The experiment introduces different attack classes in a controlled sequence and then brings back the original attack class to study retention and recovery.

The project is organized as a series of Jupyter notebooks, from the initial dataset analysis to the final comparison of results.

## Research Paper

**Title:** Knowledge Retention and Recovery in Network Intrusion Detection under Recurring Concept Drift

**Author:** Hariprasad Reddy

**Affiliation:** SIES (Nerul) College of Arts, Science and Commerce, Navi Mumbai

As part of this project, I prepared a research paper examining how continual learning strategies retain previously learned attack patterns while adapting to new ones. The paper presents the research methodology, experimental design, comparative results, and findings on knowledge retention and recovery.

[Read the Full Research Paper (PDF)](paper/Research_Paper.pdf)

## Research objectives

- Examine how a static classifier responds when previously unseen attack classes are introduced.
- Compare balanced replay memory with recency-biased memory.
- Measure how well the original attack knowledge is retained after learning other attack classes.
- Observe how the models recover when the original attack pattern returns.

## Dataset

The experiments use the [CIC-IDS2017 dataset](https://www.unb.ca/cic/datasets/ids-2017.html) from the Canadian Institute for Cybersecurity, University of New Brunswick.

The preprocessing notebooks use three CSV files from the MachineLearningCSV distribution:

- `Tuesday-WorkingHours.pcap_ISCX.csv`
- `Wednesday-workingHours.pcap_ISCX.csv`
- `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv`

The selected traffic is grouped into four classes: `BENIGN`, `BRUTE_FORCE`, `DOS`, and `WEB_ATTACK`. Preprocessing includes standardizing labels, converting feature columns to numeric values, handling invalid values and removing duplicate records.

The raw and large processed CSV files are not included in the recommended GitHub repository. Download the original data from the official source and place the three files in a local `data/` folder.

## Experimental design

The experiment simulates recurring concept drift using a controlled sequence:

```text
A_initial           B              C              A_return
Brute Force   -->   DoS     -->    Web Attack --> Brute Force
```

Each phase contains 1,000 attack samples and 1,000 benign samples for updating the model, along with a separate test set of 500 attack and 500 benign samples. The initial and returning Brute Force samples are drawn from non-overlapping blocks. The sampling seed is 42.

| Strategy | Approach |
| --- | --- |
| Static baseline | Train once on the initial concept and evaluate without updating the model. |
| Replay continual learning | Retrain on incoming data together with a balanced memory of earlier classes. |
| Forgetting-based continual learning | Retrain using incoming data and a recency-biased memory, giving more space to recent samples while retaining older examples. |

All three strategies use Random Forest classifiers with 200 trees. The two continual learning strategies use a memory capacity of 1,000 samples; the recency-biased strategy allocates up to 700 samples to the current data. The models are retrained on selected data rather than updated through an incremental Random Forest API.

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Project structure

```text
Continual-Learning-IDS/
├── 01_Dataset_Analysis.ipynb
├── 02_Data_Preprocessing.ipynb
├── 03_Create_Recurring_Stream.ipynb
├── 04_Static_Baseline.ipynb
├── 05_Replay_Continual_Learning.ipynb
├── 06_Forgetting_Based_Learning.ipynb
├── 07_Final_Comparison_Analysis.ipynb
├── experiment_data/
├── figures/
├── results/
├── requirements.txt
├── .gitignore
└── README.md
```

The `data/` and `processed_data/` directories are local working folders. `experiment_data/` contains the prepared update and test sets and their manifest, `results/` contains the saved evaluation tables, and `figures/` contains the research plots. Share derived datasets only if permitted by the dataset terms and any research collaborators.

## Running the project

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook from the project root:

```bash
jupyter notebook
```

### Reproduce the full experiment

1. Download the dataset from the official source and place the three required CSV files in `data/`.
2. Open the notebooks in numerical order and run all cells.

| Notebook | Purpose |
| --- | --- |
| 01 | Inspect dataset files, class distributions, missing values, infinities and duplicates. |
| 02 | Clean data, standardize labels and save class-specific datasets. |
| 03 | Build the recurring A → B → C → A stream with separate update and test sets. |
| 04 | Train and evaluate the static baseline. |
| 05 | Evaluate replay-based continual learning. |
| 06 | Evaluate recency-biased forgetting. |
| 07 | Compare adaptation, retention and recovery and generate result tables and figures. |

### Run only the model experiments

If the prepared `experiment_data/` folder is available, start at notebook 04. To inspect the existing results without training, open notebook 07 with the saved `results/` folder.

Notebook 07 currently writes its generated PNG files to the project root. Move them to `figures/` if you want to maintain the repository layout shown above.

## Results

The values below are rounded from the saved attack-specific evaluation tables in `results/`.

| Evaluation (attack-specific F1) | Static | Replay | Forgetting |
| --- | ---: | ---: | ---: |
| Initial Brute Force | 0.9980 | 0.9980 | 0.9980 |
| DoS | 0.0000 | 0.9970 | 0.9960 |
| Web Attack | 0.0000 | 0.9960 | 0.9950 |
| Brute Force retention after Web Attack | — | 0.9930 | 0.9970 |
| Returning Brute Force before recovery | 0.9970 | 0.9920 | 0.9940 |
| Final recovery | — | 0.9990 | 0.9960 |

The static baseline retained its ability to recognize the initial class but could not recognize the newly introduced attack classes. Both continual learning approaches learned the new classes in this controlled experiment.

The forgetting-based approach showed a smaller drop in Brute Force F1 after the intervening phases. Replay achieved a higher F1 at the final recovery checkpoint. These findings describe this experiment, not a universal ranking of the learning strategies.

## Research visualizations

### Retention of previously learned attack patterns

![Knowledge retention](figures/fig1_knowledge_retention.png)

### Change in Brute Force F1

![Change in F1](figures/fig2_f1_change.png)

### Recovery when the original attack returns

![Recovery performance](figures/fig3_recovery_performance.png)

### Adaptation versus retention

![Adaptation and retention](figures/fig4_adaptation_retention.png)

### Difference in recovery performance

![Recovery difference](figures/fig5_recovery_difference.png)

## Limitations and future work

- The stream is a controlled simulation using selected attack classes, not a live network deployment.
- The results are based on a single sampling seed and fixed experimental design.
- Some plots in notebook 07 use rounded hardcoded values; they should be generated directly from the comparison tables in future runs.
- The support-aware macro metric helper in notebook 07 currently includes classification-report summary rows as well as class rows. Those summary rows must be excluded before using the macro metrics in a paper. The attack-specific F1 values above are taken from individual class rows.
- Further experiments could include more attack classes, multiple random seeds, different memory sizes and additional models.

## Dataset reference

Iman Sharafaldin, Arash Habibi Lashkari, and Ali A. Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization," 4th International Conference on Information Systems Security and Privacy (ICISSP), Portugal, January 2018.

Dataset source: https://www.unb.ca/cic/datasets/ids-2017.html
