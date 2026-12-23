This page documents the parameters found in the `okvis_config` configuration YAML file. This file defines the hardware setup of cameras, LiDAR, GNSS, and IMU sensors attached to your system, as well as tuning parameters for the SLAM frontend and estimator. These parameters have an important effect on the accuracy of the state-estimator. Incorrect extrinsic calibration between our reference frames can cause the system to diverge, so please pay attention to the frame conventions defined in the paper

---

# `cameras`

A list of camera configurations. Each entry corresponds to one physical camera.

### `T_SC`

**Type:** 4×4 transformation matrix (flattened to 16 values, row-major)

The rigid-body transformation from the **camera frame** into the **sensor frame** (i.e., IMU if the imu is enabled, else the first camera). This encodes both the rotation and translation between the camera and the reference frame of the system. If your camera is physically misaligned or repositioned, this matrix needs to be updated via calibration.

### `image_dimension`

**Type:** `[width, height]` in pixels

The resolution of the camera image. Must match the actual output resolution of the camera.

### `downsample_event_stream_resolution_to`

**Type:** `[width, height]` in pixels

Optional, event cameras only. Resolution the events are processed at. Keep the calibration at full sensor resolution.

### `distortion_coefficients`

**Type:** list of floats

Lens distortion coefficients used to correct for optical distortion. The number and meaning of values depend on `distortion_type`.

### `distortion_type`

**Type:** string

The distortion model to use. Common values:
- `radialtangential` — standard OpenCV-style model with radial and tangential components
- `equidistant` — used for fisheye/wide-angle lenses. PLEASE NOTE THAT equidistant with all distortion parameters set to 0 DOES NOT MEAN the image is undistorted. 

### `focal_length`

**Type:** `[fx, fy]` in pixels

The focal length of the camera in the horizontal (`fx`) and vertical (`fy`) directions. Determined during camera calibration.

### `principal_point`

**Type:** `[cx, cy]` in pixels

The optical center of the image, i.e., where the camera's optical axis intersects the image plane. Determined during camera calibration.

### `cam_model`

**Type:** string

The camera projection model. Typical values:
- `pinhole` — standard perspective projection model
- `eucm` — The EUCM camera projection model

### `camera_type`

**Type:** string

Indicates the image type produced by the camera:
- `gray` — grayscale images
- `rgb` — color images
- `event` — event camera (requires `-DBUILD_EVENT_SUPPORT=ON`, see [README-events.md](https://github.com/ethz-mrl/OKVIS2-X/blob/main/README-events.md))

### `mapping`

**Type:** boolean

Whether this camera is used for dense mapping. Set to `true` to enable mapping with this camera. This tells the submapping interface that the measurements of this camera should be used for mapping, if possible.

### `mapping_rectification`

**Type:** boolean

Whether to apply rectification to images from this camera before using them for mapping. Required when `mapping: true` and using a stereo pair.

### `slam_use`

---

# `lidar`

Configuration for the LiDAR sensor. If set, it means that there is a LiDAR sensor to be used by your system. If not, please delete from your config file.

### `T_SL`

**Type:** 4×4 transformation matrix (flattened to 16 values, row-major)

The rigid-body transformation from the **LiDAR frame** to the **sensor frame**. Similar to `T_SC` for cameras — must reflect the physical mounting of the LiDAR.

### `elevation_resolution_angle`

**Type:** float (degrees)

The angular resolution of the LiDAR in the vertical (elevation) direction. A smaller value means denser vertical point cloud coverage.

### `azimuth_resolution_angle`

**Type:** float (degrees)

The angular resolution of the LiDAR in the horizontal (azimuth) direction. A smaller value means denser horizontal point cloud coverage.

---

# `gps_parameters`

Optional config. If provided, OKVIS2-X will try to fuse GPS.

### `data_type`: cartesian

**Type:** String

Input data type, see README for specification on supported data formats

### `r_SA`
**Type:** Vector (3x1)
Lever arm of GPS antenna with respect to IMU

### `yaw_error_threshold`
**Type:** float
Threshold on estimated yaw error in initialization [in degree]

### `robust_gps_init`
**Type:** bool
Allows some more robust initialization of GPS-VIO extrinsics (more robust outlier filtering, refinement optimization upon initialization)

---

# `camera_parameters`

Global camera parameters that apply across all cameras.

### `timestamp_tolerance`

**Type:** float (seconds)

The maximum allowed time difference between camera frames to consider them synchronized. Frames with timestamps differing by more than this value will not be treated as a multi-camera pair.

### `sync_cameras`

**Type:** list of camera indices

Indices of the cameras that should be synchronized together. For example, `[0, 1]` means camera 0 and camera 1 are treated as a synchronized stereo pair. If your system has three cameras that need to be synchronized for the SLAM usage, please adapt accordingly (e.g. [0, 1, 2])

### `image_delay`

**Type:** float (seconds)

A time offset applied to image timestamps to compensate for a known delay between image capture and timestamp recording. (i.e., true timestamp = image_timestamp - image_delay) Set to `0.0` if no correction is needed.

### `event_slicing_frequency`

**Type:** float (Hz)

Required with event cameras. Rate at which the event stream is cut into slices (one slice ≈ one frame).## 

### `online_calibration`

Online calibration settings applied during runtime.

| Parameter | Type | Description |
|---|---|---|
| `do_extrinsics` | bool | Whether to refine extrinsic calibration between cameras and IMUs during online operation |
| `do_extrinsics_final_ba` | bool | Whether to refine extrinsics at the end of a sequence while performing a final bundle adjustment |
| `sigma_r` | float | Noise standard deviation for online extrinsic position refinement (meters) during the online calibration |
| `sigma_alpha` | float | Noise standard deviation for online extrinsic rotation refinement (radians) during the online calibration |
| `sigma_r_final_ba` | float | Noise standard deviation for online extrinsic position refinement (meters) during the final bundle adjustment extrinsics calibration |
| `sigma_alpha_final_ba` | float |  Noise standard deviation for online extrinsic rotation refinement (radians) during the final bundle adjustment extrinsics calibration |

### `deep_stereo_indices`

**Type:** list of camera indices

Indices of the cameras used as input to the deep stereo depth estimation network.

### `fov_scale`

**Type:** float

Scaling factor applied to the camera field of view used internally. A value of `1.0` uses the calibrated FoV as-is. Adjust if you observe issues with feature detection near image borders.

---

## `imu_parameters`

Configuration for the IMU (Inertial Measurement Unit).

### `use`

**Type:** boolean

Whether to use the IMU at all. Set to `false` to run in a vision-only mode (needs at least two cameras then).

### `a_max` / `g_max`

**Type:** float

Maximum measurable acceleration (`a_max`, in m/s²) and angular velocity (`g_max`, in rad/s) of the IMU. These are hardware limits — consult your IMU's datasheet. Past this limits, the system performs a saturation and performs IMU integration with these values

### Noise Parameters

These control how the system models IMU measurement noise. Consult your IMU datasheet or use values from an Allan variance analysis.

| Parameter | Description |
|---|---|
| `sigma_g_c` | Gyroscope noise density (rad/s/√Hz) |
| `sigma_a_c` | Accelerometer noise density (m/s²/√Hz) |
| `sigma_bg` | Initial gyroscope bias uncertainty (rad/s) |
| `sigma_ba` | Initial accelerometer bias uncertainty (m/s²) |
| `sigma_gw_c` | Gyroscope bias random walk noise density (rad/s²/√Hz) |
| `sigma_aw_c` | Accelerometer bias random walk noise density (m/s³/√Hz) |

### `g`

**Type:** float (m/s²)

The magnitude of gravitational acceleration at your location. Standard value is `9.81007`.

### `g0`

**Type:** `[x, y, z]` (rad/s²/√Hz)

Initial gyroscope bias estimate. Typically `[0, 0, 0]` if unknown at startup.

### `a0`

**Type:** `[x, y, z]` (m/s²)

Initial accelerometer bias estimate. Can be set from a static calibration measurement.

### `s_a`

**Type:** `[x, y, z]`

Accelerometer scale factors per axis. A value of `[1.0, 1.0, 1.0]` means no scale correction is applied.

### `T_BS`

**Type:** 4×4 transformation matrix (flattened, row-major)

The rigid-body transformation from the **body frame** to the **IMU frame**. Only used for publishing through ROS, but has no effect on the state-estimator's accuracy.

---

## `frontend_parameters`

Parameters controlling visual feature detection and matching.

| Parameter | Type | Description |
|---|---|---|
| `detection_threshold` | float | Detection threshold. By default the uniformity radius in pixels. (BRISK parameter) |
| `absolute_threshold` | float | Absolute Harris corner detection threshold. Features below this are always rejected. |
| `matching_threshold` | float | Maximum descriptor distance allowed for a successful feature match. Lower is stricter |
| `octaves` | int | Number of image pyramid octaves used for feature detection. `0` means single scale. |
| `max_num_keypoints` | int | Maximum number of keypoints extracted per image frame. Lower allows for faster runtimes but lowers the accuracy. |
| `keyframe_overlap` | float | Minimum required overlap (0–1) between frames for a new keyframe to be created. Higher values create keyframes more aggressively. |
| `use_cnn` | bool | Whether to use a CNN-based to perform semantic segmentation of images and filter our keypoints associated to people or the sky. |
| `parallelise_detection` | bool | Whether to run feature detection in parallel across threads. |
| `num_matching_threads` | int | Number of threads used for feature matching. |
| `ransac_min_inlier_ratio` | float | Optional (default `0.7`). Minimum inlier ratio for RANSAC to succeed. |

### `do_outlier_rejection`

Optional, both default to `true`.

| Parameter | Type | Description |
|---|---|---|
| `ransac` | bool | Reject outlier matches with RANSAC. |
| `reprojection` | bool | Reject observations by reprojection error and re-optimise. |

### `superevent`

Required with event cameras.

| Parameter | Type | Description |
|---|---|---|
| `detection_threshold` | float | SuperEvent detection threshold (typically 0.01–0.05). |
| `matching_threshold` | float | Maximum descriptor distance for a match (around 0.25). |
| `max_num_keypoints` | int | Maximum number of keypoints per camera and slice. |

---

## `estimator_parameters`

Parameters controlling the state estimator and loop closure behaviour.

| Parameter | Type | Description |
|---|---|---|
| `num_keyframes` | int | Number of keyframes maintained in the active estimation window. |
| `num_loop_closure_frames` | int | Number of loop-closure frames in the active estimation window. |
| `num_imu_frames` | int | Number of non-keyframe frames kept in the sliding window. |
| `do_loop_closures` | bool | Whether to detect and correct for loop closures. Disable to reduce CPU load. |
| `do_final_ba` | bool | Whether to run a final bundle adjustment over the full trajectory when the session ends. |
| `enforce_realtime` | bool | Whether to drop estimator iterations to maintain real-time processing speed. |
| `realtime_min_iterations` | int | Minimum optimisation iterations even when `enforce_realtime` is active. |
| `realtime_max_iterations` | int | Maximum optimisation iterations per frame under real-time constraints. |
| `realtime_time_limit` | float (s) | Time budget per frame for the estimator when running in real-time mode. |
| `realtime_num_threads` | int | Number of threads for real-time estimation. |
| `full_graph_iterations` | int | Number of iterations for the full graph optimisation (only done when performing a loop-closure). |
| `full_graph_num_threads` | int | Number of threads for full graph optimisation. |
| `p_dbow` | float | Minimum similarity score threshold for a loop closure candidate (DBoW2 score, 0–1). |
| `drift_percentage_heuristic` | float | Heuristic threshold (as a percentage of trajectory length) above which loop closure corrections are flagged as potentially unreliable. |

---

## `output_parameters`

Parameters controlling visualisation and output features.

| Parameter | Type | Description |
|---|---|---|
| `display_topview` | bool | Show a top-down map view during operation (only when using the okvis2-x apps). |
| `display_matches` | bool | Visualise feature matches between frames. Useful for debugging. |
| `display_overhead` | bool | Display an overhead visualisation of the estimated trajectory (only when using the okvis2-x apps). |
| `enable_submapping` | bool | Enable submap-based mapping. If set to false, no submaps or dense mapping will be performed (less compute requirements). |