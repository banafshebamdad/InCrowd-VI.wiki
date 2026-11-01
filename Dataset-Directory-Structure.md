## Dataset Organization

The InCrowd-VI dataset is organized by recording location. Each location contains one or more sequences, including the original VRS recordings, Meta Machine Perception Services (MPS) outputs, and prepared data for SLAM evaluation.

### Directory Structure

A typical location follows this structure:

```text
InCrowd-VI/
└── <location>/
    ├── <sequence>.vrs
    ├── <sequence>.vrs.json
    ├── <sequence>_WOA.mp4
    │
    ├── mps_<sequence>_vrs/
    │   ├── slam/
    │   │   ├── online_calibration.jsonl
    │   │   ├── semidense_points.csv.gz
    │   │   ├── semidense_observations.csv.gz
    │   │   └── summary.json
    │   ├── vrs_health_check.json
    │   └── vrs_health_check_slam.json
    │
    └── sequences/
        ├── calibration.txt
        └── <sequence>/
            ├── imu/
            ├── semidense_points.csv.gz
            ├── trj_gt_ns_wxyz.txt
            ├── trj_gt_ns_xyzw.txt
            └── ...
```

### Extracted Images

To reduce download size, the pre-extracted `left_images`, `right_images`, and `rgb_images` directories are excluded.

Researchers can generate these images locally from the original `.vrs` files using the tools provided in this repository.