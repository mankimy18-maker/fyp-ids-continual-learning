# Multi-Task Intrusion Detection System Using Continual Learning

Final Year Project, UiTM. Author: Iman Hakimy Bin Azrui Nizam. Supervisor: Dr. Muhammad Azizi Bin Mohd Ariffin.

A multi-task IDS (shared encoder + two task heads) trained on CICIDS2017. It learns Task 1 (Benign, Botnet, DDoS, Web Attack) and then Task 2 (Benign, Brute Force, Infiltration, PortScan), and compares ways to reduce catastrophic forgetting.

## Scenarios
| Scenario | Task 1 Acc (after) | Task 1 F1 | Task 2 Acc | Forgetting Rate |
|---|---|---|---|---|
| A Baseline (fine-tune) | 0.8868 | 0.8602 | 0.9984 | 0.1043 |
| B EWC only | 0.8494 | 0.8242 | 0.9981 | 0.1417 |
| C Replay only | 0.9343 | 0.9049 | 0.9949 | 0.0568 |
| D EWC + Replay | 0.9370 | 0.9075 | 0.9944 | 0.0541 |

Task 1 accuracy before Task 2 training: 0.9911. Forgetting Rate = max(0, Acc_before - Acc_after).

Note: results vary slightly between runs (random init, replay sampling). The table above is the run reported in the thesis.

## Run
1. Download CICIDS2017 (MachineLearningCVE CSVs) from https://www.unb.ca/cic/datasets/ids-2017.html. The dataset is not included here.
2. Open `FYP_IDS_CL.ipynb` in Google Colab, upload the CSVs to Drive, and set `DATA_DIR` in the setup cell.
3. Run all cells.

## Contents
- `FYP_IDS_CL.ipynb`: full pipeline (data, model, EWC, replay, 4 scenarios, charts)
- `index.html`: results dashboard with before/after demo
- `final_results_4scenarios.csv`: result table
- `chart1_accuracy.png`, `chart2_forgetting_rate.png`, `chart3_task1_trend.png`: result charts
- `requirements.txt`: Python dependencies
