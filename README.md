# Marine Debris Detection — MARIDA + SegFormer
**Author:** Yacine  
**Course:** Designing AI — Individual Project  
**Deadline:** April 27, 2026

## Project Overview
Satellite-based marine debris detection system using SegFormer (mit-b2) 
on the MARIDA Sentinel-2 dataset. The system detects plastic debris in 
satellite imagery to enable interception before it reaches the ocean.

## Notebooks (run in order)
| # | Notebook | Description |
|---|----------|-------------|
| 01 | EDA_and_Baseline.ipynb | Dataset exploration, binary remapping, NDWI baseline (F1=0.013) |
| 02 | SegFormer_Experiments.ipynb | Initial SegFormer runs, mit-b0 experiments (F1=0.093) |
| 03 | Config_ABCD_Experiments.ipynb | Full experiment suite — Config A (F1=0.209), Config B (F1=0.337) |
| 04 | Two_Stage_Cascade.ipynb | Two-stage cascade — Stage 1 classifier (F1=0.863) + Config B |
| 05 | Ultimate_Model.ipynb | 15-class training with spectral indices and curriculum learning |
| 06 | Trajectory_Analysis.ipynb | Debris-to-ocean trajectory estimates for Indonesia + Vietnam |
| 07 | Localisation_Model.ipynb | Heatmap-based debris localisation — distance-tolerant evaluation |

## Key Results
| Model | F1 | Notes |
|-------|-----|-------|
| NDWI Baseline | 0.013 | Spectral index only |
| Run 1 (mit-b0) | 0.093 | Binary BCE+Dice |
| Config A | 0.209 | SegFormer full-image |
| Config B | 0.337 | SegFormer patch-based — best single model |
| Two-stage Cascade | 0.158 | Stage 1 (image) + Stage 2 (patch segmentation) |
| Ultimate | 0.714* | 15-class + spectral indices (*patch-level only) |
| Localisation Model | 69.3% within 20px | Heatmap regression, σ=7, best-peak evaluation |

## Checkpoints
See checkpoints/ folder. Details in data/README.md.

## Requirements
```
pip install transformers==4.40.0 rasterio segmentation-models-pytorch 
            timm accelerate torch geopandas folium pyproj shapely
```
