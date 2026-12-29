# COVID-19 in Bangladesh

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sarkar21/covid19/blob/master/Covid19_Bangladesh.ipynb)

A Python notebook that uses public data to answer five questions about the pandemic in Bangladesh: when the waves came, how quickly deaths followed cases, whether enough testing was done, how the death rate changed as people were vaccinated, and how the country compares with the rest of South Asia.

![Daily cases and deaths in Bangladesh, 2020 to 2022, split into five waves](images/waves.png)

## What the data says

Figures are as of 6 December 2026.

- Bangladesh has reported 2,052,280 cases and 29,531 deaths. 69% of the deaths were in 2021.
- The biggest wave ran from May to November 2021, with 789,628 cases and 15,712 deaths.
- The wave of early 2022 peaked almost as high, but had 0.32 deaths per 100 reported cases against 1.99 in the 2021 wave. By then 35% of people were fully vaccinated, up from 3%. The virus variant had also changed, so this does not prove that vaccines alone made the difference.
- More than 5% of tests were positive on 68% of the days with data, so many infections were probably missed.
- Bangladesh has the third lowest number of reported deaths per million people among the eight South Asian countries.

## Run it

Click **Open in Colab** above, then choose **Runtime → Run all**. You need a Google account, but no data key.

To run it on your own computer:

```
pip install pandas matplotlib scipy jinja2 notebook
jupyter notebook Covid19_Bangladesh.ipynb
```

To get newer figures, set `REFRESH = True` in the first data cell. This downloads the full world file, about 200 MB.

## Files

| File | What it is |
|---|---|
| `Covid19_Bangladesh.ipynb` | The notebook, with its results |
| `data/covid19_south_asia.csv` | Daily figures for eight South Asian countries and the world |
| `images/waves.png` | The chart above |

## Source

Data: Edouard Mathieu and others (2020), *COVID-19 Pandemic*, [Our World in Data](https://ourworldindata.org/coronavirus), used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The CSV here is a smaller extract of their file. Cases and deaths come from the World Health Organization.

This is a data exercise, not medical advice.
