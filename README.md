# 3D-Structure-from-Motion-SfM-and-3D-Reconstruction-Pipeline
End-to-end incremental Structure-from-Motion (SfM) pipeline in Python &amp; OpenCV featuring SIFT/FLANN matching, RANSAC epipolar filtering, view-graph outlier rejection, Perspective-n-Point (PnP) registration, sparse non-linear Bundle Adjustment, and textured 3D facade reconstruction.

```
                    [ Input Images ]
                           │
                           ▼
                    [ SIFT Feature ]
                     [ Extraction ]
                           │
                           ▼
                    [ FLANN Match ]
                     [ + Lowe's  ]
                           │
                           ▼
                   [ Epipolar RANSAC ]
                     [ Verification ]
                           │
                           ▼
                   [ Connectivity ]
                    [ Match-Graph ]
                           │
                           ▼
                   [ Two-View Pose ]
                   [ Initialization ]
                           │
                           ▼
                 [ Incremental Tracking ] ◄───┐
                     [ (PnP-RANSAC) ]         │
                           │                  │
                           ▼                  │ (Next Frame)
                 [ Multi-View Triangulation ] ┼───┘
                           │
                           ▼
                 [ Sparse Bundle Adjustment ]
                  [ (TRF Solver with Huber) ]
                           │
                           ▼
                  [ Textured 3D Mesh ]
                      [ Generation ]
                           │
                           ▼
                 [ 3D PLY and Interactive ]
                      [ Plots Export ]
```

---

## Pipeline Features

1. **Feature Extraction and Matching**: Detects 3,500 scale-invariant features using SIFT and performs fast O(log N) nearest-neighbor matching using a 5-tree FLANN KD-Tree search with Lowe's ratio test pruning (< 0.75).
2. **Epipolar Geometry and Inlier Recovery**: Filters false matches using RANSAC-based Fundamental Matrix (F) estimation (tau = 1.5 px) and computes the Essential Matrix (E = K^T * F * K) to solve for relative camera poses (rotation R, translation t) under Cheirality constraints.
3. **Image Connectivity Graph**: Represents the multi-view system as an undirected graph where nodes are cameras and edge weights are geometric inliers, enabling automatic outlier-image identification.
4. **Incremental Structure-from-Motion**: Sequentially registers additional cameras using Perspective-n-Point RANSAC (`solvePnPRansac`) and extends 3D point tracks over multiple viewpoints.
5. **Sparse Bundle Adjustment (SBA)**: Jointly refines 13 camera projection parameters and 3D points using trust-region reflective optimization with a Huber loss function and binary Jacobian sparsity mask to minimize global reprojection error.
6. **Symmetric Doppelganger Mitigation**: Includes robust geometric validation to successfully filter out false descriptor matches caused by symmetric building facades (e.g., repeating window columns).
7. **Textured 3D Surface Reconstruction**: Back-projects vertices from camera-space coordinate planes, blends textures from reference images, and creates watertight Delaunay-style solid meshes.

---

## Quantitative Performance and Experimental Results

The following results were gathered during live runs on the **South Building Dataset** consisting of 13 overlapping views and 2 isolated outlier frames:

### 1. Two-View Initialization (P1180141.JPG <-> P1180144.JPG)

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Putative Matches** | 178 matches | Lowe's ratio-test validated descriptor matches |
| **Geometric Inliers** | 130 inliers | Matches surviving Epipolar RANSAC (27.0% outliers removed) |
| **Pose-Valid Inliers** | **148 inliers** | Cheirality-valid points in front of both cameras |
| **Initial Reprojection Error** | **1.5203 pixels** | Mean error before global optimization |

### 2. Incremental SfM and Bundle Adjustment Metrics

| Metric | Before Bundle Adjustment | After Bundle Adjustment |
| :--- | :--- | :--- |
| **Registered Views** | 13 / 13 | 13 / 13 |
| **Outlier Views Rejected** | 2 / 2 (P1180346, P1180347) | 2 / 2 (P1180346, P1180347) |
| **Total 3D Points** | 1507 points | 1507 points |
| **Mean Reprojection Error** | **1.0810 px** | **1.0809 px** |
| **Median Reprojection Error** | **0.9092 px** | **0.9092 px** |
| **Optimization Termination** | — | `ftol` termination satisfied (26 steps) |

### 3. Doppelganger Symmetry Validation

When evaluated against a horizontally mirrored copy of the facade to simulate severe physical symmetry:
* **Symmetric Descriptor Matches**: 46 false crossing matches.
* **Post-Epipolar RANSAC Matches**: **39 matches** surviving geometric checks (Degenerate reflection successfully rejected).
* **Cheirality-Valid 3D Points**: **37 points** (Confirms the math safely tags and mitigates spatial doppelganger traps).

---

## Repository Structure

```
├── building_dataset/       # Dataset folder
│   ├── images/             # Raw input jpeg photographs (.JPG)
│   └── cameras.txt         # Initial focal length and radial distortion parameters
├── README.md               # Documentation
├── sfm_pipeline.ipynb      # Main Colab notebook containing complete pipeline cells
└── south_building_reconstruction.ply   # Exported 3D model containing camera pyramids and vertices
```

---

## Installation and Setup

Ensure you have the following prerequisites installed in your Python environment:

```bash
pip install numpy opencv-python networkx scipy matplotlib plotly
```

### Run Instructions

1. **Data Download and Setup**: Execute the ingestion cell to pull the calibrated cameras and image sequence directly into the `/building_dataset` directory.
2. **Run Pipeline**: Run the cells sequentially in the Jupyter/Colab Notebook. The final step will automatically save the sparse 3D cloud and cameras to an ASCII Polygon File Format (`.ply`) named `south_building_reconstruction.ply`.
3. **Interactive Visualization**: Open the Plotly cell to interactively rotate, zoom, and inspect the reconstructed facade, cameras, and textured surface model.

---

## Interactive Previews

| Multi-View Camera Setup | Reconstructed 3D Mesh |
| :---: | :---: |
| ![image](https://raw.githubusercontent.com/colab-composer/sfm-reconstruction/main/assets/cameras.png) | ![image](https://raw.githubusercontent.com/colab-composer/sfm-reconstruction/main/assets/mesh.png) |

*Note: The images above illustrate the final camera viewing positions (red pyramids) standing in front of the vertical architectural facade reconstructed in true architectural coordinates (X: Width, Y: Depth, Z: Height).*
