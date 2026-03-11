This page documents the parameters found in the mapping configuration YAML file. This file controls how the system builds and maintains 3D maps from depth sensor data, including submap management, volumetric map settings, and occupancy data fusion parameters. If you are experiencing mapping inconsistencies (not all maps are visible while operating or there are too many frame drops) please read these carefully. 

---

# `general`

Top-level parameters controlling outputs, sensor processing, submap behaviour, and alignment.


### `results_directory`

**Type:** string (file path)

The directory where output files (meshes) will be saved. Make sure this path exists and is writable before running the system (overwritten when path given via command line, s. README on how to use the apps).

### `write_mesh_output`

**Type:** boolean

Whether to export the reconstructed 3D map as a mesh file upon completion. Set to `false` to skip mesh export and save time/disk space.


### `sensor_measurement_downsampling`

**Type:** integer

Downsampling factor applied to incoming sensor measurements. A value of `1` means every measurement is used. A value of `2` would use every other measurement, reducing CPU load at the cost of map update frequency. For images, this means we process one out of every `sensor_measurement_downsampling` depth images incoming. In the LiDAR case this means we process one out of every `sensor_measurement_downsampling` LiDAR ray measurements incoming from a pointcloud. If you experience that there are many frame-drops or that the integration rate to SuperEight2 is lower than your measurement frequency, please consider increasing this value.

### `depth_image_resolution_downsampling`

**Type:** integer

Downsampling factor applied to the resolution of depth images before integration into the map. For example, `2` halves the image resolution in each dimension.


### `submap_kf_threshold`

**Type:** integer

The number of new keyframes required before a new submap is started. Lower values create submaps more frequently, which can improve localisation flexibility but increases memory usage. A new submap can be triggered if we either have more keyframes than this number or the submap overlap ratio is lower AND there have been a minimum number of depth allocations larger than `submap_min_frames`

### `submap_overlap_ratio`

**Type:** float (0–1)

The minimum required spatial overlap between adjacent submaps. A higher value forces more overlap, which improves map-to-map alignment but may trigger earlier submap creation.

### `submap_min_frames`

**Type:** integer

The minimum number of depth frames a submap must integrated before a new submap. If you observe that the submaps are not continuous, reduce the number of minimum number of submap integrations (especially important if you have frame drops due to computational demands). 

### `near_plane`

**Type:** float (meters)

The minimum depth distance at which sensor measurements are accepted into the map. Readings closer than this are discarded. Tune this to avoid integrating noisy near-range data.

### `far_plane`

**Type:** float (meters)

The maximum depth distance at which sensor measurements are accepted. Readings beyond this are discarded. Reducing this value focuses reconstruction on nearby geometry and reduces noise from long-range measurements. Also, the lower this number, the faster we integrate depth into SuperEight2.

### `use_map_to_map_factors`

**Type:** boolean

Whether to use map-to-map alignment factors when optimising submap poses. Enabling this improves global consistency of the map by correcting drift between submaps.

### `use_map_to_live_factors`

**Type:** boolean

Whether to use map-to-live alignment factors, i.e. aligning the current live sensor data against existing submaps. Enabling this improves localisation accuracy during active operation. 

### `n_factors_per_state`

**Type:** integer

The number of 3D points sampled from each depth image to use as alignment factors. Higher values provide more constraints for alignment at the cost of increased computation. This is a threshold for both the map to live and the map to map factors. The mroe factors you have the more accurate but the slower the optimization will be.

### `voxel_grid_resolution`

**Type:** float (meters)

The voxel size used when downsampling point clouds for alignment. A larger voxel size speeds up alignment but reduces precision. Should generally be smaller than the map resolution (`map.res`).

### `sensor_error`

**Type:** float (meters)

The 1-sigma standard deviation of the depth sensor observation noise. This is used to weight sensor measurements during map fusion. Consult your sensor's datasheet or characterise this empirically. When using the depth networks, these already provide the uncertainty used for the integration. 

### `use_uncertainty`

**Type:** bool

Whether to use the depth uncertainty. If true, the network-predicted depth uncertainty will be used as weighting in occupancy integration and map-to-map/map-to-frame factors. This will reduce noises in the reconstructed mesh.

---

# `map`

Parameters defining the volumetric map structure.

### `dim`

**Type:** `[x, y, z]` in meters

The physical dimensions of the map volume. For example, `[51.2, 51.2, 51.2]` defines a cubic map of 51.2 m per side. The map is centred on the starting position of the system. Increase this if you want larger submaps, but note that memory usage scales with volume.

### `res`

**Type:** float (meters)

The spatial resolution of each voxel in the map. Smaller values produce higher resolution maps but increase memory and computation requirements significantly. For example, `0.2` means each voxel represents a 20 cm cube. It is important to note that the ratio between `dim` and `res` should be a power of 2^n. If not, Supereight will increase the dimensions until the ratio is 2^n. The ratio determines how quickly you can integrate depth measurements. A submap with `dim` 51.2 and `res` of 0.2 will be slower than one with `dim` 25.6 and the same `res`.
 
---

# `data`

Parameters controlling how occupancy and surface data are fused into the volumetric map. These are SuperEight2 specific parameters and we recommend the reader to check for a better explanation the [official repository](https://github.com/ethz-mrl/supereight2)


### `surface_boundary`

**Type:** float

The occupancy value that defines the surface boundary. Voxels above this log-odds value are considered occupied (inside a surface), and voxels below are considered free.

### `min_occupancy` / `max_occupancy`

**Type:** float

The clipping range for occupancy values in a voxel in log-odds

#### `log_odd_min` / `log_odd_max`

**Type:** float

The minimum and maximum log-odds values that can be allocated by one measurement. These act as saturation limits — preventing any single measurement from becoming so certain (occupied or free) that it can reject all rpevious measurements


### `fs_integr_scale`

**Type:** float

Scaling factor for the free-space integration region in front of a surface. Higher values extend the free-space carving further behind the sensor ray before the surface, which can help clean up noise but may erode thin surfaces.

### `const_surface_thickness`

**Type:** boolean

Whether to use a constant surface thickness model. If `false`, the surface thickness adapts based on distance and uncertainty (see `tau` parameters below). Setting this to `true` simplifies the model but reduces accuracy at varying depths.


### `uncertainty_model`

**Type:** string

The model used to compute per-measurement depth uncertainty. Options typically include:
- `linear` — uncertainty grows linearly with distance. 
- `quadratic` - ucnertainty grows quadratically with distance.

### `tau_min_factor` / `tau_max_factor`

**Type:** float

Minimum and maximum scaling factors for the surface thickness `tau` (the integration band around the surface). The actual thickness is computed as a function of distance and voxel size. Increase `tau_max_factor` to thicken surfaces at long range.

### `k_tau`

**Type:** float

Rate at which surface thickness `tau` grows with distance. Higher values make surfaces thicker at longer ranges.

### `sigma_min_factor` / `sigma_max_factor`

**Type:** float

Minimum and maximum scaling factors for the per-voxel depth uncertainty `sigma`. The actual uncertainty is computed as:
```
sigma = 3 × sigma_factor × voxel_dim
```

where `voxel_dim` is the map resolution. `sigma_min_factor` sets the uncertainty floor (close range), and `sigma_max_factor` sets the ceiling (long range).

### `k_sigma`

**Type:** float

Rate at which depth uncertainty `sigma` grows with distance. Higher values model a sensor whose noise increases more steeply with range.