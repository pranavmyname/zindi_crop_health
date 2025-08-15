# Crop Health Classification Solution

## Project Structure

```
zindi_crop_health/
│
├── train.csv                    # Training dataset
├── test.csv                     # Testing dataset
├── SampleSubmission.csv        
├── crop_health_model_v1.pkl     # Saved trained LightGBM model
├── crop_health_metadata_v1.pkl  # Model metadata and encoders
│
├── downloads/                   # Downloaded satellite imagery
│   └── *.tif                   # Sentinel-2 images
│
├── selected_submission.ipynb    # Main notebook
├── environment.yml             # Conda environment file
└── README.md                   # This file
```

## Setup Instructions

1. Create conda environment:
```bash
conda env create -f environment.yml
conda activate crop_health
```

2. Verify the required datasets are present in the root directory:
- train.csv
- test.csv
- SampleSubmission.csv
- selected_submission.ipynb

3. Verify the 'downloads' directory exists with satellite imagery

## Running Order

1. Execute `selected_submission.ipynb` which contains all the necessary code:
   - Data loading and preprocessing
   - Feature engineering
   - Model training
   - Inference and submission generation

## Feature Description

The model uses several vegetation indices calculated from Sentinel-2 bands:

1. **NDVI** (Normalized Difference Vegetation Index)
   - Measures vegetation health
   - Uses NIR and Red bands
   - Range: -1 to 1

2. **EVI** (Enhanced Vegetation Index)
   - Improved sensitivity in high biomass regions
   - Uses NIR, Red, and Blue bands

3. **NDWI** (Normalized Difference Water Index)
   - Indicates vegetation water content
   - Uses NIR and Green bands

4. **GNDVI** (Green Normalized Difference Vegetation Index)
   - Chlorophyll content indicator
   - Uses NIR and Green bands

5. Additional indices:
   - SAVI (Soil Adjusted Vegetation Index)
   - MSAVI (Modified Soil Adjusted Vegetation Index)
   - AVI (Advanced Vegetation Index)
   - NDMI (Normalized Difference Moisture Index)
   - MSI (Moisture Stress Index)

## Environment Requirements

### Hardware Requirements
- Minimum 8GB RAM
- 4+ CPU cores
- 5 GB free disk space for imagery
- NVIDIA GPU (optional)

### Software Requirements
See `environment.yml` for complete package list. Key dependencies:
- Python 3.9+
- rasterio
- geopandas
- lightgbm
- scikit-learn
- pandas
- numpy

## Execution Time Estimates

1. **Data Downloading & Preprocessing**: ~150 minutes
   - Loading CSVs and initial preprocessing
   - Geometry operations

2. **Feature Engineering**: ~2 minutes
   - Processing satellite imagery
   - Calculating vegetation indices
   - Highly dependent on number of images

3. **Model Training**: ~1 minutes
   - LightGBM model training
   - Cross-validation
   - Feature importance calculation

4. **Inference**: ~1 minutes
   - Generating predictions
   - Creating submission file

Total expected runtime: 5 minutes (if using the downloaded data)
                        150 minutes (if downloading from scratch)
Note: Times are estimated based on recommended hardware specifications and internet speed. Actual runtime may vary based on system configuration.

## Additional Notes

- The solution uses LightGBM for its efficiency with categorical features and ability to handle missing values
- Feature engineering focuses on vegetation indices known to be relevant for crop health assessment
- The model achieves competitive performance while maintaining reasonable computational requirements
