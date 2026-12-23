# Indian Ocean Sea Surface Temperature Analysis (1990–2024)

## Project Overview

This project investigates historical sea surface temperature (SST) patterns across three selected regions of the Indian Ocean: the Arabian Sea, Bay of Bengal, and Equatorial Indian Ocean.

Using NOAA Extended Reconstructed Sea Surface Temperature (ERSSTv6) data, this study examines long-term temperature trends, regional differences, and seasonal variations from January 1990 to December 2024.

## Research Question

How have sea surface temperatures changed across selected regions of the Indian Ocean between 1990 and 2024, and how do their seasonal temperature patterns differ?

## Study Regions

| Region | Latitude | Longitude |
|---|---|---|
| Arabian Sea | 5°N–25°N | 50°E–75°E |
| Bay of Bengal | 5°N–25°N | 80°E–100°E |
| Equatorial Indian Ocean | 10°S–5°N | 60°E–100°E |

These are approximate study boundaries selected for this analysis.

## Dataset

- **Source:** NOAA National Centers for Environmental Information (NCEI)
- **Dataset:** Extended Reconstructed Sea Surface Temperature (ERSSTv6)
- **Temporal resolution:** Monthly
- **Spatial resolution:** 2° × 2°
- **Study period:** 1990–2024
- **Observations:** 420 monthly records

Dataset links:
- [NOAA ERSSTv6 Data Access](https://www.ncei.noaa.gov/data/sea-surface-temperature-extended-reconstructed/v6/access/)
- [NOAA ERSST Product Information](https://www.ncei.noaa.gov/products/extended-reconstructed-sst)

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Xarray
- SciPy
- Dask

## Methodology

1. Downloaded monthly NOAA ERSSTv6 NetCDF files for 1990–2024.
2. Combined the monthly files using Xarray.
3. Extracted SST data for the three selected Indian Ocean regions.
4. Calculated latitude-weighted regional mean temperatures.
5. Checked the processed dataset for missing regional observations.
6. Calculated annual average SST values.
7. Applied linear regression to estimate long-term temperature trends.
8. Calculated monthly climatological averages to investigate seasonal variability.

## Key Findings

### Linear Temperature Trends

| Region | Estimated Trend (°C/decade) | R² |
|---|---:|---:|
| Arabian Sea | 0.2103 | 0.6156 |
| Bay of Bengal | 0.1896 | 0.6312 |
| Equatorial Indian Ocean | 0.1756 | 0.5938 |

All three regions show positive linear temperature trends over the study period.

The Arabian Sea has the highest estimated warming rate among the three selected regions.

### Seasonal Temperature Variability

| Region | Warmest Month | Coolest Month | Temperature Range |
|---|---|---|---:|
| Arabian Sea | May | January | 3.27°C |
| Bay of Bengal | May | January | 2.70°C |
| Equatorial Indian Ocean | April | August | 1.36°C |

The Equatorial Indian Ocean exhibits the smallest monthly temperature range, indicating comparatively lower seasonal variability.

## Visualizations

The project includes four visualizations:

1. Monthly SST variations (1990–2024)
2. Annual average SST trends
3. Linear regression warming trends
4. Monthly climatological temperature patterns

The corresponding PNG files are available in the `graphs/` folder.

## Repository Contents

- `indian_ocean_sst_analysis.ipynb` – Complete Python analysis notebook.
- `monthly_sst_data.csv` – Processed monthly regional SST data.
- `annual_sst_averages.csv` – Annual regional SST averages.
- `monthly_climatology.csv` – Monthly climatological averages.
- `graphs/` – Generated visualizations.
- `README.md` – Project documentation.
- `.gitignore` – Git ignore configuration.
- `LICENSE` – MIT License.

## Conclusion

This analysis identifies positive linear SST trends across the three selected Indian Ocean regions between 1990 and 2024, with differences in their seasonal temperature variability.

The Arabian Sea exhibits the highest estimated linear warming rate, while the Equatorial Indian Ocean demonstrates the smallest monthly temperature range.

This project demonstrates the application of Python-based scientific computing, climate data processing, statistical analysis, and visualization to investigate regional ocean temperature patterns.

## Future Scope

- Investigate relationships between SST variability and climate phenomena such as ENSO and the Indian Ocean Dipole.
- Compare SST trends with additional climate datasets.
- Explore regional differences in seasonal and interannual variability.
- Apply statistical methods that account for temporal autocorrelation.

## Author

Biotechnology Graduate | Interested in Bioinformatics, Computational Biology, and Climate Science.

## Acknowledgements

NOAA National Centers for Environmental Information (NCEI) for providing the ERSSTv6 dataset.
