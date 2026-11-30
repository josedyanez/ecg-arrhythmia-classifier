# ❤️ ECG Arrhythmia Classifier

Classifying heartbeats from real ECG signals with machine learning, from signal exploration to an interactive app.

> 🚧 **Status: in progress.** Data exploration is done; the first model is next. See the [roadmap](#-roadmap) below.

---

## 💡 Why this project

In university I built a simple ECG circuit (transistors and op-amps) and visualized its signal in Python. That got me interested in what these signals can reveal. This project is a separate, new step: it uses a **public dataset of real clinical recordings** (not data from that circuit) to train machine learning models that recognize **abnormal heartbeats**.

The goal is a model that receives a single heartbeat and predicts its type: normal, or one of several kinds of arrhythmia.

---

## 📊 The data

This project uses the [ECG Heartbeat Categorization Dataset](https://www.kaggle.com/datasets/shayanfazeli/heartbeat) on Kaggle, built from the **MIT-BIH Arrhythmia Database** (PhysioNet), a widely used reference in ECG research.

- Each row is **one heartbeat** cut from a longer recording.
- Each beat has **187 samples** of the signal (sampled at 125 Hz, about 1.5 seconds), normalized to a 0–1 range. Shorter beats are padded with zeros.
- The last column is the **label**, assigned by cardiologists:

| Label | Class | Description |
|---|---|---|
| 0 | Normal | Normal beat |
| 1 | Supraventricular | Premature beat originating above the ventricles |
| 2 | Ventricular | Premature beat originating in the ventricles |
| 3 | Fusion | Mix of a normal and a ventricular beat |
| 4 | Unknown | Beats that don't fit the other classes (e.g., paced beats) |

**Training set:** 87,554 beats · **Test set:** 21,892 beats

**First finding:** the classes are highly imbalanced. About **83%** of the training beats are normal, and only **0.7%** are fusion beats. A model that always predicts "normal" would reach 83% accuracy while detecting zero arrhythmias, so this project evaluates models with **per-class recall, F1-score and confusion matrices**, not accuracy alone.

---

## 🗺️ Roadmap

- [x] Project setup (repository, virtual environment, dependencies)
- [x] Load the data and check the class distribution
- [x] Explore the data: compare heartbeat shapes across classes
- [ ] Baseline model: logistic regression
- [ ] Better models: decision tree and random forest
- [ ] Handle class imbalance and compare models with the right metrics
- [ ] Engineer signal features (peak height, interval between peaks) using electronics background
- [ ] Interactive app to classify a heartbeat
- [ ] Deploy the app to the cloud

---

## ▶️ How to run it

```bash
git clone https://github.com/josedyanez/ecg-arrhythmia-classifier.git
cd ecg-arrhythmia-classifier
python -m venv .venv
```

Activate the environment:
- **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
- **macOS / Linux:** `source .venv/bin/activate`

Then install the dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset from [Kaggle](https://www.kaggle.com/datasets/shayanfazeli/heartbeat) and extract the CSV files into a `data/` folder at the root of the project. The data is not included in this repository.

Open the notebooks in `notebooks/` with Jupyter or VS Code.

---

## 📁 Project structure

```
ecg-arrhythmia-classifier/
├── data/               # dataset (not tracked by Git)
├── notebooks/
│   └── 01_exploration.ipynb
├── requirements.txt
└── README.md
```

---

## ⚠️ Disclaimer

This is an **educational project**. It is not a medical device and must not be used for diagnosis.

---

## 👤 Author

**Jose David Yanez** — Electronic Engineer · MS Computer Science student at CU Boulder
[LinkedIn](https://www.linkedin.com/in/josedyanez/) · [GitHub](https://github.com/josedyanez)
