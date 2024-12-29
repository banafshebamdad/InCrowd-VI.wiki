# Calibration Data

The **InCrowd-VI Dataset** includes detailed calibration data for all visual and inertial sensors used during data collection. This calibration ensures accurate alignment and interpretation of sensor measurements, providing essential information about the intrinsic properties of the sensors and their spatial relationships within the device.

Every sensor on the Meta Aria glasses has its own local coordinate system. The 6DoF pose (rotation and translation) of each sensor is represented relative to the "Device frame," which, by default, corresponds to the local frame of the left Mono Scene (SLAM) camera. This consistent frame of reference is critical for ensuring precise localization, mapping, and data fusion in real-world environments.

![Sensors and Sensor Directions on Project Aria Devices](https://github.com/<your-repo>/<branch>/images/aria_local_frames.png)

*Figure 1: Sensors and their coordinate frames on the Project Aria device.*

---

## Camera Calibration

The calibration parameters for the cameras include intrinsic properties such as focal length and principal point, as well as extrinsic transformations relative to the device frame.

### Camera-RGB
- **Label:** `camera-rgb`  
- **Principal Point:** `[717.441, 710.694]`  
- **Focal Length:** `[610.638, 610.638]`  
- **Projection Parameters:**  
  `[610.638, 717.441, 710.694, 0.391123, -0.372473, -0.183776, 1.62528, -2.011, 0.724231, 0.00063839, 0.000393043, -0.00132759, 0.000506715, 0.000366752, 1.52082e-05]`  
- **Image Size (w, h):** `[1408, 1408]`  
- **Transformation (T_Device_Camera):**  
  - **Translation:** `[-0.00466605, -0.012263, -0.00534259]`  
  - **Quaternion (x, y, z, w):** `[0.333159, 0.0382166, 0.0361243, 0.941403]`  

### Camera-SLAM-Right
- **Label:** `camera-slam-right`  
- **Principal Point:** `[320.417, 241.424]`  
- **Focal Length:** `[241.534, 241.534]`  
- **Projection Parameters:**  
  `[241.534, 320.417, 241.424, -0.0250991, 0.0960096, -0.0609144, 0.00310551, 0.00494918, -0.000960008, 0.00150085, 0.00130722, -0.00277454, 1.01254e-06, -0.00125154, 6.58148e-05]`  
- **Image Size (w, h):** `[640, 480]`  
- **Transformation (T_Device_Camera):**  
  - **Translation:** `[0.00448552, -0.111286, -0.0886988]`  
  - **Quaternion (x, y, z, w):** `[0.616999, 0.00562289, 0.0233838, 0.786596]`  

### Camera-SLAM-Left
- **Label:** `camera-slam-left`  
- **Principal Point:** `[319.549, 241.053]`  
- **Focal Length:** `[241.511, 241.511]`  
- **Projection Parameters:**  
  `[241.511, 319.549, 241.053, -0.0260245, 0.101142, -0.0690348, 0.00911172, 0.0028779, -0.000697964, 0.000474806, -0.00139549, -0.00138129, -6.54548e-05, 0.00170535, 1.64803e-05]`  
- **Image Size (w, h):** `[640, 480]`  
- **Transformation (T_Device_Camera):**  
  - **Translation:** `[6.93889e-18, -1.38778e-17, 0]`  
  - **Quaternion (x, y, z, w):** `[0, 0, 0, 1]`  

---

## IMU Calibration

The IMUs are calibrated to align their measurements with the device frame. This calibration includes translation and rotation parameters.

### IMU-Left
- **Label:** `imu-left`  
- **Transformation (T_Device_Imu):**  
  - **Translation:** `[0.000468627, -0.000339592, -0.00663459]`  
  - **Quaternion (x, y, z, w):** `[-0.703607, -0.709333, 0.0337018, 0.0254678]`  

### IMU-Right
- **Label:** `imu-right`  
- **Transformation (T_Device_Imu):**  
  - **Translation:** `[0.00545985, -0.104976, -0.090118]`  
  - **Quaternion (x, y, z, w):** `[-0.7819, -0.0722759, 0.066716, 0.615596]`  

---

This calibration data, combined with the spatial relationships depicted in Figure 1, provides a complete understanding of sensor alignment and their roles in the data collection process.
