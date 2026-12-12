# Encoding high-cardinality categorical features for customs fraud detection

Code for my MSc thesis (Data Science & Society, Tilburg University).

## Data
The synthetic customs import declaration dataset of Jeong et al. (2022) is not included here.
Download `df_syn_train_eng.csv`, `df_syn_valid_eng.csv` and `df_syn_test_eng.csv` from
https://github.com/Seondong/Customs-Declaration-Datasets and place them in the working folder.

## Running
Open `thesis_pipeline.ipynb` in Google Colab and run all cells.
The notebook mounts Google Drive and uses the folder `MyDrive/Thesis`; change `THESIS_DIR` to use another folder.
Results are written to `results_cv/`. Finished runs are skipped when the notebook is restarted (`RESUME = True`).

## Results
The `results` folder contains the output files of the runs reported in the thesis, for example
`results_all.csv` (all runs), `bootstrap_cv.csv` (bootstrap comparisons), `test_results.csv` (test set)
and the `rq3_…` files (error analysis).

## Software
Python 3.13.18, scikit-learn 1.6.1, pandas 2.2.3, NumPy 2.4.6, SciPy 1.16.3, Matplotlib 3.10.0,
LightGBM 4.6.0, CatBoost 1.2.10, XGBoost 3.4.1, category_encoders 2.11.2, PyTorch 2.14.1 (CPU).
