# When is the wind lighter for outdoor dialogue, 08:00 or 15:00?

SFT6526 Exploratory Data Analysis  
Team RoomTone — Daniil Mikhailov (37474) and Iskander Raviliev (37004)

We compare the same two local times across three New York area weather stations. The 08:00 mean was lower on 249 of 364 days. The mean difference was 2.38 mph.

## Run the notebook

Use Python 3.12. Open a terminal in the extracted project folder.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab Wind.ipynb
```

Choose **Restart Kernel and Run All Cells**. The data are included. The notebook recreates `data/wind_checks.csv` and uses seed 42 for resampling.

## Files

- [Wind.ipynb](Wind.ipynb) contains all nine stages and their outputs.
- [Report.pdf](Report.pdf) and [Slides.pptx](Slides.pptx) present the results.
- [Contribution.pdf](Contribution.pdf) lists the team roles and signature fields.
- [weather.csv](data/weather.csv) is the original CSV. [dictionary.csv](data/dictionary.csv) describes the fields. [wind_checks.csv](data/wind_checks.csv) lists every flagged wind reading.

## Data and software

Hadley Wickham, [nycflights13 weather](https://nycflights13.tidyverse.org/reference/weather.html), [CC0](https://cran.r-project.org/package=nycflights13). The [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/request/download.phtml) collected the hourly airport observations. We used the [Rdatasets CSV](https://github.com/vincentarelbundock/Rdatasets/blob/master/csv/nycflights13/weather.csv) on 22 December 2026. The file covers 1 January to 30 December 2013.

We used Python 3.12.10, pandas 3.0.5, NumPy 2.4.6, Matplotlib 3.11.2 and IPython 9.17.1. The Q-Q plot uses Python’s statistics.NormalDist. ReportLab produced the PDFs and python-pptx the slides.
