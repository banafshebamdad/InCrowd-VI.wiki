# Dataset File Structure

This page provides detailed descriptions of the files included in each sequence of the InCrowd-VI Dataset.

## Files and Descriptions

| **File Name**               | **Description**                                                                                                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| sequence_name.vrs         | Raw data in `.vrs` format. [Tools](https://github.com/banafshebamdad/InCrowd-VI/tree/main/tools/dataset_generation) in the repository can be used to extract stereo and RGB images as needed.         |
| sequence_name.mp4         | A video file to visualize the recorded sequence.                                               |
| imu-left_ns.txt           | High-frequency IMU data from the left sensor with timestamps in nanoseconds. Contains angular velocity (`w_x`, `w_y`, `w_z`) and linear acceleration (`a_x`, `a_y`, `a_z`).         |
| imu-left_sec.txt          | Same as `imu-left_ns.txt`, but timestamps are in seconds.                                                                                                                         |
| imu-right_ns.txt          | High-frequency IMU data from the right sensor with timestamps in nanoseconds. Contains angular velocity (`w_x`, `w_y`, `w_z`) and linear acceleration (`a_x`, `a_y`, `a_z`).                                                                                                     |
| imu-right_sec.txt         | Same as `imu-right_ns.txt`, but timestamps are in seconds.                                                                                                                        |
| [semidense_points.csv.gz](https://facebookresearch.github.io/projectaria_tools/docs/data_formats/mps/slam/mps_pointcloud)   | Compressed semi-dense 3D point cloud data for spatial analysis and mapping.                                                                                                       |
| trj_gt_ns_wxyz.txt        | Ground-truth trajectory with timestamps in nanoseconds. Contains position (`tx`, `ty`, `tz`) and orientation quaternions (`qw`, `qx`, `qy`, `qz`).                                 |
| trj_gt_ns_xyzw.txt        | Same as `trj_gt_ns_wxyz.txt`, but quaternion components are reordered as (`qx`, `qy`, `qz`, `qw`).                                                                                |
| `trj_gt_ms_wxyz.txt` | Ground-truth trajectory with timestamps in milliseconds. Contains position (`tx`, `ty`, `tz`) and orientation quaternions (`qw`, `qx`, `qy`, `qz`). |
| `trj_gt_ms_xyzw.txt` | Same as `trj_gt_ms_wxyz.txt`, but quaternion components are reordered as (`qx`, `qy`, `qz`, `qw`). |
| trj_gt_sec_wxyz.txt       | Ground-truth trajectory with timestamps in seconds. Contains position (`tx`, `ty`, `tz`) and orientation quaternions (`qw`, `qx`, `qy`, `qz`).                                     |
| trj_gt_sec_xyzw.txt       | Same as `trj_gt_sec_wxyz.txt`, but quaternion components are reordered as (`qx`, `qy`, `qz`, `qw`).                                                                                |

---

## File Format Details

### IMU Data
IMU files (`imu-left` and `imu-right`) include the following fields:

`#timestamp, w_x [rad s^-1], w_y [rad s^-1], w_z [rad s^-1], a_x [m s^-2], a_y [m s^-2], a_z [m s^-2]`

- `timestamp`: Time in seconds or nanoseconds, depending on the file.
- `w_x`, `w_y`, `w_z`: Angular velocity in radians per second.
- `a_x`, `a_y`, `a_z`: Linear acceleration in meters per second squared.

### Ground-Truth Trajectories
Ground-truth trajectory files provide the device's position and orientation in the world frame. The files use one of the following formats:

1. `trj_gt_ns_wxyz.txt`, `trj_gt_ms_wxyz.txt`, and `trj_gt_sec_wxyz.txt`
2. `trj_gt_ns_xyzw.txt`, `trj_gt_ms_xyzw.txt`, and `trj_gt_sec_xyzw.txt`

- `timestamp`: Time in nanoseconds, milliseconds, or seconds, depending on the file.
- `tx`, `ty`, `tz`: Translation in the world frame (meters).
- `qw`, `qx`, `qy`, `qz`: Quaternion representing orientation, ordered according to the filename.

---

