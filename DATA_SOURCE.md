# Data Sources

I used the CSV files supplied with my data science course. I have removed them from the current repository tree and kept the notebooks. I do not have verified original download URLs or redistribution licences for all of these course files.

To reproduce an exercise, place the original file at the path below and run the notebook from its own directory. The paths are relative to the repository root.

| Dataset path | Notebook(s) that read it |
| --- | --- |
| `data_visualization/athlete_events.csv` | `visualization_seaborn.ipynb` |
| `data_visualization/netflix_titles.csv` | `pandas_matplotlib.ipynb` |
| `data_visualization/titanic.csv` | No local CSV read found in the visualization notebooks; the Titanic example uses `sns.load_dataset("titanic")` |
| `pandas/Advertising.csv` | `pandas_alistirma_1.ipynb` |
| `pandas/CIA_Country_Facts.csv` | `pandas_alistirma_3.ipynb` |
| `pandas/Pandas Ekstra/7-concat_data1.csv` | `pandas_ekstra_1.ipynb` |
| `pandas/Pandas Ekstra/7-concat_data2.csv` | `pandas_ekstra_1.ipynb` |
| `pandas/Pandas Ekstra/7-merge_data1.csv` | `pandas_ekstra_1.ipynb` |
| `pandas/Pandas Ekstra/7-merge_data2.csv` | `pandas_ekstra_1.ipynb` |
| `pandas/Pandas Ekstra/8-apply_function_data.csv` | `pandas_ekstra_2.ipynb` |
| `pandas/csv1.csv` | `pandas_2.ipynb`, `pandas_3.ipynb` (Cafe Sales course file) |
| `pandas/hotel_booking_data.csv` | `pandas_bitirme.ipynb` |
| `pandas/movie_scores.csv` | `pandas_5.ipynb` |
| `pandas/mpg.csv` | `pandas_5.ipynb`, `pandas_alistirma_3.ipynb` |
| `pandas/tips.csv` | `pandas_4.ipynb`, `pandas_alistirma_1.ipynb`, `pandas_alistirma_2.ipynb` |

The Seaborn examples also load Penguins and Titanic directly using `sns.load_dataset()`. See the [Seaborn example datasets](https://github.com/mwaskom/seaborn-data) for those library datasets. I have not confirmed that the local MPG or Tips CSV files are identical to the Seaborn versions.

## Privacy and reproducibility

The hotel booking course file contains names, emails and phone-number fields. I have not verified whether they are synthetic. Do not redistribute the file or its saved output before reviewing those fields. Removing files from the current tree does not remove earlier Git history or notebook outputs.

A similarly named dataset may have a different schema or contents. Use the original course files where possible.
