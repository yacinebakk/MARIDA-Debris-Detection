# Data Access

## MARIDA Dataset
- **Source:** https://zenodo.org/record/5151941
- **Paper:** Kikaki et al. (2022), PLOS ONE
- **Size:** ~2GB
- **Contents:** 1,381 Sentinel-2 patches (256×256px, 11 bands, 16 classes)
  with pixel-level annotations and confidence maps

---

## HydroRIVERS Dataset (required for Trajectory notebook only)

- **Source:** https://hydrosheds.org/products/hydrorivers
- **Required file:** Asia region — Shapefile format (91MB)
- **Used by:** 06_Trajectory_Analysis.ipynb only

### Download Instructions
1. Go to https://hydrosheds.org/products/hydrorivers
2. Click **"Asia — Shapefile — Download"** (91MB)
3. You will need to register a free account to download
4. Extract the zip file — you will get a folder containing:
   - HydroRIVERS_v10_as.shp
   - HydroRIVERS_v10_as.dbf
   - HydroRIVERS_v10_as.shx
   - HydroRIVERS_v10_as.prj
5. Place the entire extracted folder anywhere inside your project root
6. The notebook will find it automatically via:
   PROJECT_ROOT.rglob('*HydroRIVERS*.shp')
   So no path update is needed as long as it is somewhere under PROJECT_ROOT

### Citation
Lehner, B., Grill G. (2013). Global river hydrography and network routing: 
baseline data and new approaches to study the world's large river systems. 
Hydrological Processes, 27(15): 2171–2186.

## Download Instructions
1. Go to https://zenodo.org/record/5151941
2. Download the MARIDA dataset zip file
3. Extract to a folder named `MARIDA/` with the following structure:
   ```
   MARIDA/
     patches/
       S2_*/
         S2_*_N.tif       (11-band image)
         S2_*_N_cl.tif    (class mask)
         S2_*_N_conf.tif  (confidence map)
     splits/
       train_X.txt
       val_X.txt
       test_X.txt
   ```
4. Update PROJECT_ROOT in each notebook to point to your local path

## Checkpoints
Pre-trained model checkpoints are included in the `checkpoints/` folder.
To use them, update CHECKPOINT_DIR in each notebook to point to the 
`checkpoints/` folder.
