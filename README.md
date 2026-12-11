# PPOL 5200 Final Project (Fall 2026)

## Data

The analysis uses country-year data from the World Bank, the International
Telecommunication Union (ITU), and the UNESCO Institute for Statistics
(UIS). The World Bank provides control variables, the ITU provides internet
use indicators, and UNESCO UIS provides education related indicators. The project
also uses historical income classifications and Esri's *World Countries
(Generalized)* boundary files for the regional maps.

The merged dataset is `data/all_data.csv`. See
`data/all_data_codebook.csv` for variable definitions and sources.
Raw inputs are available in the shared Google Drive folder:
https://drive.google.com/drive/folders/1JjMX2Cq9TwHI6toWaGyeAvh2IYUuRIjL?usp=drive_link

## Repo structure

| Folder/File | Contents |
| --- | --- |
| `code/` | Jupyter notebooks for data preparation, mapping, and statistical analysis |
| `data/` | Input files, cleaned datasets, codebooks, and country boundaries |
| `output/` | Generated figures, regression tables, maps, and summary files |
| `requirements.txt` | List of all required packages and versions needed to run all code |

## Notebooks

| Notebook | What it does | Reads | Writes |
|---|---|---|---|
| [01_pull_world_bank_controls](code/01_pull_world_bank_controls.ipynb) | Connects to World Bank API and downloads relevant variables and countries classification | World Bank API | `data/control_variables.csv`, `data/control_variables_codebook.csv` |
| [02_clean_itu](code/02_clean_itu.ipynb) | Reads in raw ITU data related to internet usage. Cleans data so that each country-year indicator is it's own row | `data/itu_indicator_data_raw.csv` | `data/ict_country_year.csv`, `data/ict_codebook.csv` |
| [03_pull_unesco](code/03_pull_unesco.ipynb) | Connects to UNESCO API and downloads relevant variables and countries classification | UNESCO UIS API | `data/unesco_developing_countries.csv`, `data/unesco_codebook.csv` |
| [04_merge_data](code/04_merge_data.ipynb) | Reads the three csv files, merges them using year + iso3 and write the merged data and codebook | The three CSVs and codebooks above, `data/OGHIST_2026_10_08.xlsx` | `data/all_data.csv`, `data/all_data_codebook.csv` |
| [05_regional_maps](code/05_regional_maps.ipynb) | Joins `data/all_data.csv` with `data/World_Countries_Generalized.*` to generate and export regional maps | `data/all_data.csv`, `data/World_Countries_Generalized.*` | `output/latest_indicators_by_country.csv`, `output/map_*.png` (7) |
| [06_q1_internet_completion](code/06_q1_internet_completion.ipynb) | Regression analysis for Question 1, writes latex tables and charts in outputs | `data/all_data.csv` | `output/fig_*.png` (5), `output/table_main.tex`, `output/table_robust.tex`, `output/table1_clustered.tex` |
| [07_q2_girls_education_lfp](code/07_q2_girls_education_lfp.ipynb) | Regression analysis for Question 2, writes latex tables and charts in outputs | `data/all_data.csv` | `output/q2_fig1_face_value.png`, `output/q2_fig2_region_agri.png`, `output/q2_fig3_high_edu_low_lfp.png`, `output/q2_regression_table.tex`, `output/q2_sample_by_region.csv`, `output/q2_high_edu_low_lfp.csv` |

## How to run
1. Clone or download the repository and open it in Jupyter. Keep the
   folder structure intact.
2. Use a Python environment with the packages imported by the notebooks. See
   'requirements.txt' for full list of required packages. This can be done running `pip install -r requirements.txt` from the terminal.
3. **To rebuild the merged dataset:** Place the raw inputs (shared through
   Google Drive) in `data/` using the filenames listed in the notebook table. Run notebooks
   `01`–`04` in order. Notebooks `01` and `03` need internet access to retrieve data
   from the World Bank and UNESCO APIs.
4. To reproduce regional maps and statistical analyses, run Notebooks '05'-'07'. 

## Final report
Shared link to Papeeria project: https://www.papeeria.com/join?token_id=15717bbc-a510-4c75-82e7-327bb14b86d9&retry=3

The Final Report examines whether internet usage is associated with lower-secondary
education completion and how female education completion related to female labor
force participation. It presents the background literature, research questions, methods, 
and results alongside selected figures produced from the notebooks. A PDF of the Final Report
was submitted to Canvas on 12/11/26. 
