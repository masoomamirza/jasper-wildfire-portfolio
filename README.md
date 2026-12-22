# 2024 Jasper Wildfire: Remote-Sensing Assessment and Early Recovery

![Jasper National Park study area](figures/overview/study-area.png)

This project uses Landsat 8 and Landsat 9 Collection 2 Level-2 imagery to examine pre-fire vegetation and surface-temperature conditions, fire-period spectral change, burn-related disturbance, and early post-fire recovery across Jasper National Park, Alberta, Canada.

The analysis was completed for GGR335H5F: Remote Sensing Applications at the University of Toronto Mississauga. This repository is a curated portfolio presentation of the group project: it keeps the figures that communicate the analysis clearly and removes redundant year-by-year exports.

## Research question

How did pre-fire surface temperature and vegetation conditions relate to spectral change during the 2024 Jasper wildfire, and what does the Landsat record show about vegetation conditions during the first two post-fire growing seasons?

## What this repository contains

The figures are organized around the analytical story rather than by source folder:

### 1. Study area and temporal overview

- [Study area](figures/overview/study-area.png)
- [NDVI timeline: 2023-2026](figures/overview/ndvi-timeseries-2023-2026.png)
- [NBR timeline: 2023-2026](figures/overview/nbr-timeseries-2023-2026.png)
- [Pre-fire land-surface temperature: 2023-2024](figures/overview/pre-fire-lst-2023-2024.png)

The timeline figures already compare the six observation periods in one view, so separate NDVI and NBR images for each year are intentionally not included.

### 2. Fire-period and post-fire change

- [Pre-fire to fire-progression dNBR](figures/change/dnbr-pre-fire-to-fire-progression-2024.png)
- [Post-fire NBR change: first year, second year, and overall](figures/change/nbr-change-2024-2026.png)

The July-to-August dNBR map is a preliminary fire-period comparison, not a final burn-severity map. The report identifies the intended primary pre-fire/post-fire comparison as July 2024 to September 2024; however, the supplied scene archive is dated October 22, 2024. That date inconsistency must be resolved before publishing a definitive burn-severity claim.

### 3. NDVI-NBR relationship

- [Immediate post-fire relationship](figures/relationships/ndvi-vs-nbr-post-fire-2024.jpg)
- [One-year post-fire relationship](figures/relationships/ndvi-vs-nbr-one-year-2025.jpg)
- [Two-year post-fire relationship](figures/relationships/ndvi-vs-nbr-two-years-2026.jpg)

## Methods

1. Landsat 8/9 Collection 2 Level-2 surface-reflectance and surface-temperature products were obtained from the USGS.
2. Surface-reflectance bands were scaled using the USGS Level-2 conversion: `reflectance = (pixel value × 0.0000275) − 0.2`.
3. QA_PIXEL was used to remove pixels flagged as cloud, cloud shadow, cirrus, snow, or fill.
4. Imagery was clipped to the Jasper National Park boundary using Extract by Mask.
5. NDVI was calculated from Landsat bands 5 and 4: `NDVI = (NIR − Red) / (NIR + Red)`.
6. NBR was calculated from bands 5 and 7: `NBR = (NIR − SWIR2) / (NIR + SWIR2)`.
7. dNBR was calculated as `NBR(pre-fire) − NBR(post-fire)`.
8. Land-surface temperature was converted from the ST_B10 product to Celsius using the USGS scale factor and offset.
9. NDVI and NBR products were displayed using fixed -1 to +1 ranges to support visual comparison between periods.

## Results highlighted in the report

- Mean NDVI increased from 0.616 in June 2023 to 0.661 in July 2024; the report cautions that this is a comparison of different dates and growing-season conditions, not proof of improved vegetation health.
- Mean NBR increased from 0.389 to 0.455 over the same baseline/pre-fire comparison.
- Reported July 2024 LST ranged from approximately -16.65°C to 57.08°C, with a scene-wide mean of 30.48°C. June 2023 ranged from approximately -6.05°C to 49.61°C.
- The preliminary July-to-August 2024 dNBR output ranged from approximately -1.802 to 1.971, with a mean of approximately -0.026 across valid output pixels. Because it includes both burned and unburned areas and compares different scenes, the mean is not a standalone measure of fire impact.
- The NDVI-NBR relationship had displayed R² values of 0.15 immediately post-fire, 0.27 after one year, and 0.25 after two years. The report correctly interprets these as modest relationships rather than interchangeable measures or causal evidence.
- The 2026 NDVI maps appear greener than the immediate post-fire and 2025 maps, but increased greenness does not prove that the original forest ecosystem has fully recovered.

## Interpretation and limitations

The figures show spatially heterogeneous change across the park. Interpretation is limited because the analysis uses the full national park boundary rather than a wildfire perimeter, Landsat scenes do not have identical geographic coverage, the observations come from different dates and seasonal conditions, and NDVI, NBR, dNBR, and LST are indirect indicators. They cannot independently establish vegetation moisture, definitive burn severity, causation, or complete ecological recovery.

Before public release, resolve the September-versus-October 2024 labeling issue and add the original ArcGIS Pro project, processing log, or scripts if reproducibility is expected. See [`data/README.md`](data/README.md) for the exact scene inventory and sharing notes.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── data/
│   └── README.md
└── figures/
    ├── overview/
    ├── change/
    └── relationships/
```

## Data sources

- [USGS Landsat Collection 2](https://www.usgs.gov/landsat-missions/landsat-collection-2)
- [USGS Level-2 scale-factor guidance](https://www.usgs.gov/faqs/how-do-i-use-a-scale-factor-landsat-level-2-science-products)
- Jasper National Park boundary credited on the supplied maps to AltaLIS and accessed through ArcGIS Online.

## Current publication status

This is a polished visual portfolio repository, not yet a fully reproducible software repository. The supplied folder did not include processing scripts, an ArcGIS project, a requirements file, numerical tables, or a license. The raw scene archives are intentionally excluded because they are several gigabytes; exact product IDs are documented in `data/README.md`.
