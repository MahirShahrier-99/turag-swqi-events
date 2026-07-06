# turag-swqi-events

**Standardized Water Quality Index and pollution-event analysis of the Turag River, Dhaka, Bangladesh (2011–2023).**

This repository applies the standardized-index event-detection method at the core of the **FIND drought generator** (Zaniolo, Fletcher, & Mauter, 2024) to thirteen years of water-quality monitoring data. FIND characterizes droughts in streamflow through a Standardized Streamflow Index and controls their **frequency, intensity, and duration**. Here the same standardization procedure is applied to a Water Quality Index, so pollution episodes on a heavily degraded urban river can be characterized with the same triplet.

![SWQI time series and seasonal climatology](figures/Fig1_Turag_SWQI.png)

## Key results

| Property | Value |
|---|---|
| Pollution events detected | 7 over 12.9 years (1 every 1.8 years) |
| Mean event intensity | SWQI 1.18 (peak 2.99) |
| Mean event duration | 3.9 observed months (max 6) |
| Seasonal signal | Dry-season mean SWQI +0.55 vs wet-season −0.65 (Welch t = 7.5, p < 0.001) |

Nearly every detected event begins in the dry winter months, when low flow concentrates industrial effluent. The monsoon dilutes it. An upstream–downstream gradient (cleaner Kaliakoir/Bhawal reach, degraded Tongi industrial cluster) supports the same mechanism.

## Method

1. **Water Quality Index.** A weighted arithmetic WQI per sample from pH, DO, BOD, COD, TDS, chloride, and turbidity, against Bangladesh ECR and WHO surface-water standards.
2. **River-average series.** The 17 stations are pooled into one monthly series. Within-month cross-station spread is about one third of total variance, so the stations vary together in time.
3. **Standardization.** A Gamma distribution is fit to the monthly WQI (KS p = 0.88). Values are converted to non-exceedance probabilities and mapped to standard-normal deviates, producing the Standardized Water Quality Index (SWQI). This is the SSI/SPI procedure used by FIND.
4. **Event detection.** A pollution event is a run of SWQI > 0.5 lasting at least two consecutive observed months, mirroring FIND's minimum intensity and duration thresholds.

## Repository structure

```
turag-swqi-events/
├── turag_swqi_analysis.ipynb   # full analysis, executed top to bottom
├── data/
│   └── Turag_River_Input_Data.xlsx
├── figures/
│   └── Fig1_Turag_SWQI.png     # 600 dpi, two panels
├── outputs/
│   ├── turag_monthly_swqi.csv
│   └── turag_pollution_events.csv
├── requirements.txt
└── LICENSE
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook turag_swqi_analysis.ipynb
```

The notebook runs top to bottom with no manual steps and regenerates the figure and both CSVs.

## Data

Water-quality monitoring records for 17 stations along the Turag River, 2011–2023. The record is not continuous: 97 of 156 calendar months are observed, and 2016 and 2018 are absent. Section 10 of the notebook states the limitations this imposes. Data source: [add source and permission statement, e.g., Department of Environment, Bangladesh].

## Honest scope

This is water quality, not streamflow. Event timing reflects pollution concentration, which is flow-driven but is not flow. A literal FIND reproduction requires a monthly discharge record and the [published FIND code](https://github.com/m-zaniolo/FIND-drought-generator).

## Citation

Methodological source:

> Zaniolo, M., Fletcher, S., & Mauter, M. (2024). FIND: A synthetic weather generator to control drought Frequency, Intensity, and Duration. *Environmental Modelling & Software*, 172, 105927. https://doi.org/10.1016/j.envsoft.2023.105927

This repository:

> Shahrier, M. (2026). turag-swqi-events: Standardized Water Quality Index pollution-event analysis of the Turag River. GitHub repository.

## Related work

The SWQI event characterization feeds a first-author manuscript in preparation: an explainable machine learning framework for Water Quality Index prediction in the Turag River, pairing ensemble ML with SHAP-based pollution source apportionment.

## License

MIT. See [LICENSE](LICENSE).

## Contact

Mahir Shahrier · mahirshahrier27@gmail.com · [Website](https://mahirshahrier-99.github.io/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=kepgEeQAAAAJ) · [ORCID](https://orcid.org/0000-0002-9742-3688)
