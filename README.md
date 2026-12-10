# Bird Diversity in NYC

**How trees and green infrastructure affect bird diversity in NYC.**

Created by Maggie.

[![Website](https://img.shields.io/badge/Visit-Website-285b48)](https://YOUR-USERNAME.github.io/birds_maggie/)
[![Map](https://img.shields.io/badge/Explore-Interactive%20Map-477b60)](https://YOUR-USERNAME.github.io/birds_maggie/map.html)
[![Notebook](https://img.shields.io/badge/Read-Notebook-52796f)](https://YOUR-USERNAME.github.io/birds_maggie/birds_final_project.html)

## Project overview

This project explores relationships between bird diversity and urban green spaces in New York City, using eBird observations and city environmental datasets.

## Data sources

- [eBird](https://ebird.org/)
- NYC 2015 Street Tree Census
- NYC Department of Environmental Protection green infrastructure data
- National Neighborhood Data Archive park data

## Files

- `index.qmd`: website homepage
- `map.qmd`: page embedding the interactive Folium map
- `birds_final_project.ipynb`: executed notebook published as an HTML page
- `copy_final_project.html`: saved interactive map
- `copy_final_project.ipynb`: working notebook copy
- `_quarto.yml`: website settings
- `styles.scss`: website styling

## Build the website

Install [Quarto](https://quarto.org/docs/get-started/) and the packages in `requirements.txt`. From this project folder, run:

```bash
quarto render
```

The finished website is created in the `docs/` folder.

## Publish with GitHub Pages

In your GitHub repository, open **Settings → Pages**. Choose **Deploy from a branch**, select the `main` branch and `/docs` folder, then save.

Replace `YOUR-USERNAME` in this README and `_quarto.yml` with your GitHub username.
