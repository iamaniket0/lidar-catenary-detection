# LiDAR Catenary Detection

A Python package for identifying wires in LiDAR point clouds and fitting 3D catenary models.

## Installation
```bash
pip install -e .
```

## Algorithm Overview

1. **Data Loading**: Load .parquet point cloud files
2. **Clustering**: Segment individual wires using clustering algorithms
3. **Plane Fitting**: Find best-fit plane for each wire cluster
4. **Catenary Fitting**: Fit catenary curve within each plane

## Data Setup

1. Download the LiDAR parquet files from [provided source]
2. Place them in the `data/` directory
```
data/
├── file1.parquet
├── file2.parquet
└── ...
```

Note: Data files are not included in this repository.
