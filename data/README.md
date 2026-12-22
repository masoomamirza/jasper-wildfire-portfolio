# Data inventory and publication notes

The source folder contains six Landsat Collection 2 Level-2 products. The raw archives and GeoTIFF bands are not included in this GitHub-ready repository because they are too large for a clean portfolio repository and are better downloaded from the official USGS distribution.

| Period used in the analysis | Sensor | Acquisition date from metadata | Product ID | Cloud cover |
|---|---|---:|---|---:|
| Historical baseline | Landsat 8 | 2023-06-06 | `LC08_L2SP_045023_20230606_20230614_02_T1` | 3.17% |
| Pre-fire | Landsat 8 | 2024-07-17 | `LC08_L2SP_046023_20240717_20240723_02_T1` | 5.93% |
| Fire progression | Landsat 9 | 2024-08-19 | `LC09_L2SP_045023_20240819_20240820_02_T1` | 2.75% |
| Post-fire scene supplied | Landsat 9 | 2024-10-22 | `LC09_L2SP_045023_20241022_20241024_02_T1` | 12.43% |
| One year post-fire | Landsat 9 | 2025-08-22 | `LC09_L2SP_045023_20250822_20250823_02_T1` | 0.55% |
| Two years post-fire | Landsat 9 | 2026-08-25 | `LC09_L2SP_045023_20260825_20260826_02_T1` | 0.93% |

## Important inconsistency to resolve

The written report labels the immediate post-fire observation as “September 2024,” but the supplied raw scene archive and its metadata identify the acquisition date as October 22, 2024. The curated README therefore uses the neutral label “post-fire 2024” where possible. Do not describe that scene as September until the correct source scene and map export have been confirmed.

The report also discusses scene-wide averages across imagery with incomplete geographic overlap. Those values are retained as reported, but they should not be interpreted as direct fire-effect estimates without restricting comparisons to common valid pixels.

## What was excluded

- Six raw `.tar` scene archives, approximately 6 GB total.
- GeoTIFF spectral, thermal, and QA bands, approximately 1 GB total.
- Embedded metadata files, except for the inventory summarized above.
- The written course report, because it contains student IDs and group-member information that should not be reposted publicly without consent.

## Reproducibility status

The supplied project folder did not contain the ArcGIS Pro project, processing scripts, processing log, parameter file, or numerical output tables. Add those materials only after checking for personal information, course restrictions, and data-redistribution permissions.

## Official sources

- [USGS Landsat Collection 2](https://www.usgs.gov/landsat-missions/landsat-collection-2)
- [LandsatLook](https://landsatlook.usgs.gov/)
