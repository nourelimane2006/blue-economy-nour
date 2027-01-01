# blue-economy-nour
TP1: Open Science and Marine Data Analysis - fish landings and sea temperature (Master 1 Blue Economy)

## Data
- Source: class data repository https://github.com/hebboulamel-reseacher/blue-economy-data
  (teaching data, course FOSS for the Blue Economy), copied on 01/01/2027
- Licence: CC BY 4.0 (synthetic data made for teaching)
- data/raw/landings.csv: port, species (scientific name), year (2019–2023), landings_t (tonnes)
- data/raw/station_01.csv to station_05.csv: station, date (August 2025), sst_c (°C)
- data/processed/: files made by the code, never edited by hand
## How to rerun

1. Open `notebooks/analysis.ipynb` in Google Colab.
2. Select Runtime → Run all to execute the notebook.

## Results

- The highest sea surface temperature was 28.74°C at station ST04.
- Station ST03 contains 28 measurements.
- The analysis produced three figures about fish landings and sea surface temperature.

## Software

- Python 3.13.18
- pandas 2.3.2
- seaborn 0.13.2

## Licences

- Code: MIT License.
- Data: CC BY 4.0.
- Figures: CC BY 4.0.
