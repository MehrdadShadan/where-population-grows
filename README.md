# Where is the population growing, and where is it shrinking?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Where did the population grow fastest between 2015 and 2025?

- How do the continents change compared with each other?
- What is happening in Poland, where I live, and Iran, where I come from?

## 2. Data and source
Population by country and year, 1960-2025, from the World Bank ([datasets/population](https://github.com/datasets/population), CC BY 4.0). Region and area from [mledoze/countries](https://github.com/mledoze/countries) (ODbL), map from [Natural Earth](https://www.naturalearthdata.com/) (public domain).

## 3. Tools
Python, pandas, GeoPandas, Matplotlib, Tableau

## 4. What I did
- Removed groups like "World" and "Arab World" and kept only real countries.
- Calculated the average growth per year from 2015 to 2025.
- Compared countries with more than one million people.
- Drew a map and compared the continents, Poland and Iran.

## 5. What I found
**Countries:** Chad grew the fastest, 3.7% per year. Moldova and Ukraine lost the biggest share of their people.

![Fastest](images/fastest.png)

![Map](images/map.png)

**Continents:** in 1960 Europe had more than twice as many people as Africa. Now it is the other way round.

![Continents](images/continents.png)

**Poland and Iran:** in 1960 Poland had more people than Iran. In 2025 Iran has more than twice as many.

![Poland and Iran](images/poland_iran.png)

**Interactive version:** [Tableau dashboard](https://public.tableau.com/app/profile/mehrdad.shadan/viz/WorldPopulation1960-2025/Wherethepopulationgrowsandshrinks)

## 6. What was tricky in this project
- The file mixes countries with groups like "World" and "Arab World". Without cleaning, many people are counted several times.
- Very small countries change a lot when a few people move, so the ranking only has countries with more than one million people.

## 7. Limits
- The newest numbers are estimates and are often corrected later.
- The World Bank does not have a separate line for Taiwan.
- Growth can come from births or from people who move. This data does not show which one it is.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook population_growth.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
