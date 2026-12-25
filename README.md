# Jasper Wildfire: Landsat Burn Impact and Vegetation Recovery

A remote-sensing portfolio study of vegetation change associated with the 2024 Jasper Wildfire in Jasper National Park, Alberta, Canada.

## Project overview

This project uses Landsat 8 and Landsat 9 Collection 2 Level-2 imagery to examine vegetation conditions before and after the 2024 Jasper Wildfire and to summarize early post-fire recovery patterns.

The portfolio focuses on NDVI, NBR, post-fire change, and NDVI–NBR relationships. A July pre-fire scene is included only as optional temporal context; the main interpretation is based on the post-fire change and recovery figures in this repository.

## Research question

How did vegetation conditions change following the 2024 Jasper Wildfire, and what early spatial patterns of vegetation recovery are visible in the Landsat record?

## Study area

The analysis covers Jasper National Park, Alberta, Canada.

![Jasper National Park study area](figures/overview/study-area.png)

## Analysis workflow

1. Landsat 8/9 Collection 2 Level-2 imagery was used as the source data.
2. Imagery was clipped to the Jasper study-area boundary.
3. NDVI was used to represent vegetation greenness.
4. NBR was used to examine vegetation and burn-related spectral response.
5. Post-fire NBR change and NDVI–NBR relationships were used to summarize disturbance and early recovery.
6. The figures were organized as a visual portfolio of the analysis.

## Portfolio figures

### Study area and time series

- [Study-area map](figures/overview/study-area.png)
- [NDVI time series, 2023–2026](figures/overview/ndvi-timeseries-2023-2026.png)
- [NBR time series, 2023–2026](figures/overview/nbr-timeseries-2023-2026.png)

The time-series figures compare multiple observation periods in one view, so separate NDVI and NBR images for each year are intentionally not included.

### Post-fire change

- [Post-fire NBR change, 2024–2026](figures/change/nbr-change-2024-2026.png)

### NDVI–NBR relationships

- [Immediate post-fire relationship, 2024](figures/relationships/ndvi-vs-nbr-post-fire-2024.jpg)
- [One-year post-fire relationship, 2025](figures/relationships/ndvi-vs-nbr-one-year-2025.jpg)
- [Two-year post-fire relationship, 2026](figures/relationships/ndvi-vs-nbr-two-years-2026.jpg)

## Interpretation

The figures show spatially variable vegetation and spectral change across the study area, followed by early post-fire comparisons. The relationship plots provide supporting evidence for how NDVI and NBR vary together across the three post-fire periods.

This repository does not make a definitive claim about ecological recovery. Recovery should be interpreted as an initial remote-sensing signal that would require longer-term monitoring and additional validation.

## Limitations

- The analysis uses the Jasper study-area boundary rather than a fire-perimeter-only analysis.
- Landsat observations were acquired on different dates and may have different cloud, smoke, illumination, and seasonal conditions.
- NDVI and NBR are indirect spectral indicators and do not independently establish burn severity, causation, vegetation moisture, or complete ecological recovery.
- The July pre-fire imagery is optional temporal context and should not be treated as a separate final result unless its footprint and seasonal comparability are documented.
- No processing scripts, ArcGIS Pro project, numerical tables, or automated reproducibility package are included in this visual portfolio.

## Data sources

- [USGS Landsat Collection 2 Surface Reflectance](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-reflectance)
- [USGS Landsat Normalized Burn Ratio](https://www.usgs.gov/landsat-missions/landsat-normalized-burn-ratio)
- [Parks Canada 2024 Jasper Wildfire timeline](https://parks.canada.ca/pn-np/ab/jasper/visit/feu-alert-fire/feudeforet-jasper-wildfire/chronologie-timeline)
- Jasper National Park boundary credited on the supplied maps to AltaLIS and accessed through ArcGIS Online.

## Repository structure

```text
.
├── README.md
├── data/
│   └── README.md
└── figures/
    ├── overview/
    ├── change/
    └── relationships/
```

## Scope

This repository is a polished visual portfolio of the completed analysis. Raw Landsat archives are not included because of their size; the exact scene inventory and sharing notes are documented in `data/README.md`.
