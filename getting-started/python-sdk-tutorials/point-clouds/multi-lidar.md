---
description: >-
  Multi-lidar fusion in the Supervisely Python SDK: merge point clouds from multiple lidars into one
  360° point cloud episode, refine lidar extrinsic calibration from the recording itself and colour
  the points from the cameras. Format spec of calibration.json, the import options and an SDK example.
---

# Multi-lidar fusion: merge lidars, refine calibration, colorize points

## What this import does

The `multi_lidar` converter imports a recording made by several lidars (and optionally cameras and the vehicle's motion), described by one `calibration.json`, into a **Point Cloud Episodes** project. It can merge all lidars into one 360° point cloud per frame in the vehicle frame, correcting for the vehicle's own motion, refine each lidar's mount (extrinsic calibration) from the places where the lidars see the same surfaces, and colour every point from the cameras. Every step is off by default and is switched on in the `import_options` of `calibration.json`; the result is ready for 360° point cloud annotation of autonomous driving data in the Supervisely 3D labeling tool.

The converter is `supervisely.convert.pointcloud_episodes.multi_lidar.multi_lidar_converter.MultiLidarEpisodesConverter`, format name `multi_lidar`. [Auto Import](https://ecosystem.supervisely.com/apps/main-import) detects it, and in Python it runs through `sly.ImportManager`.

{% hint style="info" %}
The step-by-step guide in the user documentation: [Multi-lidar fusion use case](https://docs.supervisely.com/use-cases/automotive/multi-lidar-fusion). The format page for Auto Import users: [Multi-lidar recordings](https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/multi_lidar).
{% endhint %}

<figure><img src="../../../.gitbook/assets/multi-lidar-before-after-merge.jpg" alt="The same moment of a simulated drive seen by the roof lidar alone and by six lidars merged into one 360° point cloud"><figcaption><p>One lidar (left) and six lidars merged into one point cloud in the vehicle frame (right)</p></figcaption></figure>

The converter needs a few extra packages (scipy, pyarrow, DracoPy, and python-neo-lzf for compressed PCD files):

```bash
pip install "supervisely[multi-lidar]"
```

## Recording layout

One recording is one drive of one vehicle: several lidars, optionally cameras and the vehicle's motion, over one stretch of time. One recording is one folder with a `calibration.json`. An upload may hold several recordings (several folders), or an archive (`.zip`, `.tar`, `.tar.gz`) of them.

File and folder names are free: `calibration.json` points to them. Each sensor may use either of its layouts.

```
my_drive/
├── calibration/
│   └── calibration.json          # the key file (may also sit at my_drive/calibration.json)
├── lidar/
│   ├── roof/                     # option A: a folder of PCD files, one spin per file
│   │   ├── 1700000000.050000.pcd #   file name = the spin's time (middle of the spin), in time_unit
│   │   └── ...
│   └── front.parquet             # option B: one Parquet table, one row per spin (Draco point clouds)
├── camera/
│   ├── front/                    # option A: a folder of images, file name = capture time
│   │   ├── 1700000000.030000.jpg
│   │   └── ...
│   └── rear/
│       ├── rear.mp4              # option B: a video ...
│       └── rear.timestamps.parquet  # ... + its frame times (one row per video frame, in order)
└── ego_motion/
    └── poses.csv                 # optional: vehicle poses (.csv or .parquet); or name it in calibration.json
```

Paths in `calibration.json` are relative to the recording folder: the folder of `calibration.json`, or its parent when `calibration.json` is inside a folder named `calibration`.

**Detection rule.** A recording is recognised by a file named exactly `calibration.json` whose `lidars` object is non-empty and in which every lidar has `extrinsics_lidar_to_vehicle`. Other keys in the file (a vehicle name, notes) are ignored.

## calibration.json

```json
{
  "import_options": {
    "merge_lidars": false,
    "refine_calibration": false,
    "colorize_from_cameras": false,
    "time_unit": "us"
  },
  "lidars": {
    "roof": {
      "points": "lidar/roof",
      "extrinsics_lidar_to_vehicle": {"quaternion_xyzw": [0, 0, 0, 1], "translation_m": [0.0, 0.0, 1.95]}
    },
    "front": {
      "points": "lidar/front.parquet",
      "point_time_tick_us": 2.0,
      "extrinsics_lidar_to_vehicle": {"matrix": [[1,0,0,2.55],[0,1,0,0],[0,0,1,0.55],[0,0,0,1]]}
    }
  },
  "cameras": {
    "front": {
      "images": "camera/front",
      "intrinsics": {"width": 1280, "height": 720, "fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0,
                     "distortion": [-0.08, 0.01, 0.0, 0.0, 0.0]},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [0.5213, -0.5213, 0.4777, -0.4777], "translation_m": [1.3, 0.0, 1.6]},
      "mask": "camera/front_vehicle_mask.png"
    },
    "rear": {
      "video": "camera/rear/rear.mp4",
      "frame_timestamps": "camera/rear/rear.timestamps.parquet",
      "intrinsics": {"fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [-0.4777, -0.4777, 0.5213, 0.5213], "translation_m": [-1.6, 0.0, 1.6]}
    }
  },
  "ego_motion": "ego_motion/poses.csv"
}
```

| Key | Where | Meaning |
| --- | --- | --- |
| `import_options` | top level, optional | What the import does, see [Import options](#import-options). |
| `lidars` | top level, required | One entry per lidar; the key is the lidar's name. |
| `points` | lidar | A folder of PCD files or a `.parquet` file of Draco point clouds. |
| `extrinsics_lidar_to_vehicle` | lidar, required | The lidar's mount: lidar → vehicle. |
| `point_time_tick_us` | lidar, optional | Parquet only: the unit of the per-point time counter, in microseconds. |
| `cameras` | top level, optional | One entry per camera; the key is the camera's name. |
| `images` | camera | A folder of images (`.jpg`, `.jpeg`, `.png`, `.bmp`); file name = capture time. |
| `video` + `frame_timestamps` | camera | A video and a table (`.parquet` or `.csv`) of its frame times, one row per frame, in order. |
| `intrinsics` | camera | OpenCV pinhole `fx`, `fy`, `cx`, `cy`; optional `distortion`, `width`, `height`. |
| `extrinsics_camera_to_vehicle` | camera | The camera's mount: camera → vehicle. |
| `mask` | camera, optional | An image of the camera's view: white = own vehicle. Points under it are not coloured. |
| `ego_motion` | top level, optional | Path of the ego motion table; otherwise the only `.parquet`/`.csv` in `ego_motion/` is used. |

## Coordinate and calibration conventions

* **Vehicle frame.** One frame for all sensors. Recommended: x forward, y left, z up, metres (right-handed), origin e.g. on the ground under the rear axle or at the vehicle centre. The merged point cloud is in this frame.
* **Extrinsics are sensor → vehicle**: `p_vehicle = R · p_sensor + t`. Give either `quaternion_xyzw` (4 numbers in the order **x, y, z, w**, normalised on read) with `translation_m` (3 numbers, metres), or `matrix` (4×4 or 3×4; the rotation must be orthonormal).
* **Lidar frame.** The frame the lidar's points are in, as stored in its PCD or Parquet file.
* **Camera frame.** The OpenCV optical frame: x right, y down, z forward (the looking direction).
* **Intrinsics.** OpenCV pinhole `fx`, `fy`, `cx`, `cy` in pixels. Optional `distortion`: OpenCV coefficients, 4, 5, 8, 12 or 14 numbers (`k1 k2 p1 p2 [k3 [k4 k5 k6 ...]]`). `width` and `height` are optional: the image size the intrinsics were calibrated at. When the images have another size, `fx`, `cx` and `fy`, `cy` are scaled to it and the import log says so. `fx` and `fy` must be positive.

{% hint style="warning" %}
Quaternions are written in the order x, y, z, w. scipy's `Rotation.as_quat()` returns this order; if your tool gives w, x, y, z, reorder before writing.
{% endhint %}

## Lidar data

### Option A: a folder of PCD files

* One spin per file. The file name is the spin's time, a number in `time_unit` (e.g. `12.350000.pcd` or `1700000000123456.pcd`). Use the middle of the spin, or any fixed point of the spin, the same for all lidars.
* `ascii`, `binary` or `binary_compressed`. Fields `x y z` are required, `intensity` is optional.
* Optional per-point time, which enables motion correction point by point:
  * `timestamp`: absolute, same clock and unit as the file names. Use a float64 field (`SIZE 8`) for large values such as Unix times.
  * `time_offset`: relative to the file's time, same unit.

### Option B: one Parquet table of Draco point clouds

One row per spin, with the columns:

| Column | Meaning |
| --- | --- |
| `spin_start_timestamp` | Spin start, in `time_unit`. |
| `spin_end_timestamp` | Spin end, in `time_unit`. The spin's time is the middle of the two. |
| `draco_encoded_pointcloud` | A Draco-encoded point cloud; points in the lidar frame, metres. |

If the Draco cloud has a colour attribute with at least one channel, channel 0 is intensity (0–255). With at least three channels, channels 1 (low byte) and 2 (high byte) are the point's time since the spin start as a 16-bit counter: in units of `point_time_tick_us` when the lidar entry gives it, otherwise the counter is taken to span the spin (its largest value = spin end).

## Camera data

* **A folder of images.** The file name of each image is its capture time.
* **A video with frame times.** A table (`.parquet` or `.csv`) with one row per video frame, in order. The column used is `import_options.camera_time_column` (default `timestamp`).

## Ego motion

A `.parquet` or `.csv` table with columns `timestamp, x, y, z, qx, qy, qz, qw`: the vehicle → world pose at that time, positions in metres in any fixed world frame. Optional columns `vx, vy, vz` (body-frame velocity, m/s): if present, positions are integrated from the velocity and pulled to the logged positions over about 1 s, which smooths position noise.

The table is found automatically as the only `.parquet`/`.csv` in `ego_motion/`, or named by `"ego_motion"` in `calibration.json`. Without ego motion the lidars are merged without correcting for the vehicle's movement (the task log warns about it).

## Time rules

* One clock for the whole recording: lidars, cameras and ego motion. Any epoch: Unix time or seconds since the clip start both work.
* Every time is in `import_options.time_unit`: `s`, `ms`, `us` (default) or `ns`.
* PCD spin time = file name; image time = file name; Parquet spin time = middle of `spin_start_timestamp` and `spin_end_timestamp`; video frame time = its row in the frame-time table.
* A time that is blank or not a number (a PCD or image file name, a Parquet spin's start or end, a row of a frame-time table, a point's own time) leaves out what it belongs to. Hidden files (names starting with `.`, such as the `._` files macOS adds to archives) are ignored.

## Import options

All keys are optional. Unknown keys or wrong types are refused with a message naming the key.

| Key | Default | What it does |
| --- | --- | --- |
| `merge_lidars` | `false` | `true`: one episode per recording; every frame is all lidars merged into one 360° point cloud in the vehicle frame. `false`: one episode per lidar, its points as recorded (PCD files uploaded unchanged unless coloured or cut by `max_range_m`). |
| `refine_calibration` | `false` | `true`: fit each lidar's mount from the recording (where the lidars see the same surfaces) and use the fitted mounts; report the corrections per lidar in the task log, the task output and the dataset's custom data. Needs at least 2 lidars. Needs vehicle poses covering at least 3 frames: without them the mounts are kept as given and the task log says why. |
| `colorize_from_cameras` | `false` | `true`: give every point an RGB colour from the cameras (PCD field `rgb`; in the labeling tool, Color mode → RGB). Points no camera sees keep a grey from their intensity. |
| `time_unit` | `"us"` | Unit of every time in the recording: `s`, `ms`, `us`, `ns`. |
| `reference_lidar` | first lidar listed | The lidar whose spins set the merged episode's frames (one frame per spin). |
| `trusted_lidars` | none | Lidars whose given mounts the refinement holds exactly; the others are fitted to them. Default: the reference lidar is held. |
| `camera_time_column` | `"timestamp"` | Which column of a video's frame-time table to use. |
| `colorize_cameras` | all cameras | Names of the cameras used for colouring (the others are still attached as photos). |
| `max_range_m` | none | Drop points farther than this from their lidar (removes far noise). |

## What the import produces

* **`merge_lidars: false`.** One episode per lidar, named after the lidar (`<recording> <lidar>` when there are several recordings). Frames are its spins in time order; points stay in the lidar's own frame. Cameras are attached to every frame with extrinsics into that lidar's frame.
* **`merge_lidars: true`.** One episode named after the recording folder, one frame per spin of the reference lidar. Each other lidar contributes its spin nearest in time if it is within half a reference period; otherwise the frame goes without it (logged). With ego motion every point is moved to where it was at the frame's time: per point when the points have their own times, else per spin. PCD fields: `x y z intensity` and `rgb` when coloured.
* **Cameras (both modes).** For every frame, each camera's frame nearest in time to when the points it sees were captured (within half a spin or half a camera period) is attached as a related image (photo context) with an **extrinsic matrix** (point cloud frame → camera, including the vehicle's motion between the two times) and an **intrinsic matrix**. Images with lens distortion are undistorted to a pinhole with square pixels; the focal length is the geometric mean of the ones that keep the full width and the full height of the middle lines.
* **Datasets.** One episode goes into the target dataset; several get a nested dataset each. If an episode fails, its dataset is removed; episodes finished earlier stay.
* **Dataset description and custom data.** The description says what was done. The dataset's `custom_data` holds a `multi_lidar` object:

```json
{
  "multi_lidar": {
    "recording": "urban_drive_6_lidars",
    "lidar": null,
    "time_unit": "s",
    "frame_times": [0.05, 0.15, "..."],
    "merge_lidars": true,
    "refine_calibration": true,
    "colorize_from_cameras": true,
    "mount_corrections": [
      {"lidar": "...", "roll_deg": 0.0, "pitch_deg": 0.0, "yaw_deg": 0.0, "x_cm": 0.0, "y_cm": 0.0, "z_cm": 0.0,
       "aligned_before_pct": {"5cm": 0.0, "10cm": 0.0, "20cm": 0.0},
       "aligned_after_pct": {"5cm": 0.0, "10cm": 0.0, "20cm": 0.0}, "applied": true, "note": ""}
    ]
  }
}
```

`lidar` is the lidar's name for a per-lidar episode and `null` for a merged one. `mount_corrections` is the calibration report (below), or `null` when `refine_calibration` is off.

Labels are not imported by this format: episodes start empty, ready for annotation.

## How it works

### Merging point clouds from multiple lidars

Frames follow the reference lidar's spins. For every other lidar, the spin nearest in time within ±½ period is taken. Each lidar's points are moved to the vehicle frame by its mount, then corrected for the vehicle's motion with the ego poses:

```
p(t_ref) = Pose(t_ref)⁻¹ · Pose(t_point) · p
```

where `p` is the point in the vehicle frame at its capture time `t_point`, `Pose(t)` is the vehicle → world pose at time `t`, and `t_ref` is the frame's time.

### Lidar extrinsic calibration refinement

With `refine_calibration: true`, each lidar's mount is fitted to the other lidars:

* 10 frames spread over the recording are used.
* Each lidar's points (2–60 m from it, 30 000 sampled) are aligned to the other lidars' points: in the vehicle frame, ego-motion corrected, thinned on a 0.2 m voxel grid, with normals from 16 neighbours, keeping only planar neighbourhoods.
* The alignment is point-to-plane ICP: Gauss–Newton, Huber loss at 5 cm, and a weak prior toward the given mount proportional to the number of point pairs.
* 15 iterations per lidar, 3 rounds over all lidars starting from the one that disagrees most, with shrinking match distances (1 m → 0.15 m).
* `trusted_lidars`, or else the reference lidar, are held exactly as given; the other lidars are fitted to them and to each other.
* A lidar whose fit lacks overlap (fewer than 1000 point pairs), would move by more than 5° or 50 cm, or lines it up worse with the others (its share of points within 5 cm of their surfaces drops by more than 1 point) keeps its given mount and is reported as not applied; the others are then fitted again without it.
* Without ego motion covering at least 3 frames nothing is refined: the vehicle's movement between the lidars' spins could not be told from a mount error.

Cameras keep their given extrinsics: the refinement fits the lidars to each other.

<figure><img src="../../../.gitbook/assets/multi-lidar-two-grounds-before-after.png" alt="Side cut through the merged point cloud: with a mis-calibrated lidar the road surface appears as two layers, after calibration refinement as one"><figcaption><p>Side cut through the road: two grounds with the given mounts (top), one ground after refinement (bottom)</p></figcaption></figure>

### Lidar–camera colorization

With `colorize_from_cameras: true`:

* Per camera, a depth image is built at 2-pixel cells.
* A point is visible if it is no farther than the nearest depth within ±6 px plus a tolerance (0.25 m + 3% of the depth + a term for the ground's slope across the window). This depth test keeps a camera from painting points hidden behind a nearer object.
* Points under the camera's optional `mask` (white = own vehicle, drawn on the original image) or outside the undistorted image are not coloured.
* When several cameras see a point, the one that sees it closest to its optical axis wins.
* Points no camera sees get a grey: `70 + 0.7 × intensity` (intensity 0–255; 0–1 is scaled).

<figure><img src="../../../.gitbook/assets/multi-lidar-grey-vs-colour.jpg" alt="Merged lidar point cloud shown in intensity grey and the same point cloud coloured from six cameras"><figcaption><p>Intensity grey (left) and colours from the cameras (right)</p></figcaption></figure>

## Calibration report

With `refine_calibration: true`, the converter reports one entry per lidar: the fitted mount minus the given one, in the vehicle frame. It appears in the task log, in `custom_data["multi_lidar"]["mount_corrections"]` of the dataset, and in Python as `converter.calibration_reports` (a dict: recording name → list of entries).

| Field | Meaning |
| --- | --- |
| `lidar` | Lidar name. |
| `roll_deg`, `pitch_deg`, `yaw_deg` | Rotation correction about the vehicle's x, y, z axes, degrees. |
| `x_cm`, `y_cm`, `z_cm` | Translation correction along the vehicle's x, y, z axes, centimetres. |
| `aligned_before_pct` | With the given mount: the share (%) of the lidar's points, where the other lidars see a flat surface beside them, that lie within 5, 10 and 20 cm of that surface (keys `5cm`, `10cm`, `20cm`). |
| `aligned_after_pct` | The same with the mount used in the end. |
| `applied` | `true` if the fitted mount was used; `false` if the lidar kept its given mount. |
| `note` | Why a fit was not applied: the lidar is held (the reference or a trusted lidar), too little overlap, an implausibly large correction, a worse alignment, or no ego motion. |

## Example: a simulated drive with six lidars

The example recording is a **simulated** urban drive recorded in the CARLA simulator (CARLA 0.9.16, Town10HD): 6 lidars (a 64-beam 360° roof lidar, a 32-beam ±70° front bumper lidar and four 32-beam ±100° corner lidars at ±45° and ±135°), 6 cameras 1280×720 at 20 Hz, 20 s and 199 frames at 8.8 m/s, with ground-truth poses at 100 Hz as ego motion.

To test the refinement, **we deliberately offset three mounts** in `calibration.json`:

* `front_bumper`: pitch +1.5° and 4 cm low;
* `front_left`: yaw +1.2°;
* `rear_right`: roll +0.8° and 3 cm forward.

The import with `merge_lidars`, `refine_calibration` and `colorize_from_cameras` reported:

| Lidar | Offset we introduced | Correction reported | Points within 5 cm, before → after |
| --- | --- | --- | --- |
| `front_bumper` | pitch +1.5°, z −4 cm | pitch −1.51°, z +3.9 cm | 14% → 92% |
| `front_left` | yaw +1.2° | yaw −1.20° | 75% → 95% |
| `rear_right` | roll +0.8°, x +3 cm | roll −0.81°, x −2.8 cm | 54% → 95% |
| other three lidars | none | within 0.01° (the roof lidar is the reference, held as given) | 77–92% → 92–95% |

The share is of each lidar's points that lie within 5 cm of the surfaces the other lidars see; after refinement it is 92–95% for every lidar. The fit took about 2.5 minutes.

Simulation by [CARLA](https://carla.org/), the open-source simulator for autonomous driving research.

## Python SDK example

### 1. Write calibration.json

Build the mounts with scipy and write the file. A lidar mount is roll/pitch/yaw about the vehicle axes; a camera mount also turns the OpenCV optical frame into the vehicle frame.

```python
import json
import os

from scipy.spatial.transform import Rotation

# OpenCV camera axes (x right, y down, z forward) expressed in the vehicle frame (x forward, y left, z up)
OPENCV_TO_VEHICLE = Rotation.from_matrix([[0, 0, 1], [-1, 0, 0], [0, -1, 0]])


def lidar_mount(roll_deg, pitch_deg, yaw_deg, translation_m):
    """Lidar -> vehicle. Angles about the vehicle's x, y, z axes."""
    q = Rotation.from_euler("xyz", [roll_deg, pitch_deg, yaw_deg], degrees=True).as_quat()  # x, y, z, w
    return {"quaternion_xyzw": [float(v) for v in q], "translation_m": list(translation_m)}


def camera_mount(yaw_deg, pitch_down_deg, translation_m):
    """Camera (OpenCV optical frame) -> vehicle, for a camera looking along yaw_deg, tilted down."""
    r = Rotation.from_euler("xyz", [0.0, pitch_down_deg, yaw_deg], degrees=True) * OPENCV_TO_VEHICLE
    return {"quaternion_xyzw": [float(v) for v in r.as_quat()], "translation_m": list(translation_m)}


calibration = {
    "import_options": {
        "merge_lidars": True,
        "refine_calibration": True,
        "colorize_from_cameras": True,
        "time_unit": "s",
        "reference_lidar": "roof",
    },
    "lidars": {
        "roof": {"points": "lidar/roof", "extrinsics_lidar_to_vehicle": lidar_mount(0, 0, 0, [0.0, 0.0, 1.95])},
        "front": {"points": "lidar/front", "extrinsics_lidar_to_vehicle": lidar_mount(0, 0, 0, [2.55, 0.0, 0.55])},
        "rear_left": {"points": "lidar/rear_left", "extrinsics_lidar_to_vehicle": lidar_mount(0, 0, 135, [-1.0, 0.9, 0.8])},
    },
    "cameras": {
        "front": {
            "images": "camera/front",
            "intrinsics": {"fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0},
            # looking forward, 5° down: [0.5213, -0.5213, 0.4777, -0.4777]
            "extrinsics_camera_to_vehicle": camera_mount(0, 5, [1.3, 0.0, 1.6]),
        },
    },
}

os.makedirs("my_drive/calibration", exist_ok=True)
with open("my_drive/calibration/calibration.json", "w") as f:
    json.dump(calibration, f, indent=2)
```

### 2. Write a PCD spin with per-point times

One spin as a binary PCD with a float64 `timestamp` field, named by the spin's time:

```python
import os

import numpy as np


def write_spin(folder, xyz, intensity, point_times, spin_time):
    """xyz: (N, 3) metres in the lidar frame; intensity: (N,) 0-255;
    point_times, spin_time: the recording clock, in import_options.time_unit (here seconds)."""
    points = np.zeros(
        len(xyz),
        dtype=[("x", "<f4"), ("y", "<f4"), ("z", "<f4"), ("intensity", "<f4"), ("timestamp", "<f8")],
    )
    points["x"], points["y"], points["z"] = xyz[:, 0], xyz[:, 1], xyz[:, 2]
    points["intensity"] = intensity
    points["timestamp"] = point_times  # float64: float32 cannot hold Unix times to the microsecond
    header = (
        "# .PCD v0.7 - Point Cloud Data file format\n"
        "VERSION 0.7\n"
        "FIELDS x y z intensity timestamp\n"
        "SIZE 4 4 4 4 8\n"
        "TYPE F F F F F\n"
        "COUNT 1 1 1 1 1\n"
        f"WIDTH {len(points)}\n"
        "HEIGHT 1\n"
        "VIEWPOINT 0 0 0 1 0 0 0\n"
        f"POINTS {len(points)}\n"
        "DATA binary\n"
    )
    os.makedirs(folder, exist_ok=True)
    path = os.path.join(folder, f"{spin_time:.6f}.pcd")  # file name = the spin's time
    with open(path, "wb") as f:
        f.write(header.encode("ascii"))
        f.write(points.tobytes())
    return path


# a 10 Hz spin centred on t = 1700000000.05 s: points captured from .00 to .10
n = 1000
xyz = np.random.uniform(-20, 20, (n, 3))
intensity = np.random.uniform(0, 255, n)
point_times = np.linspace(1700000000.00, 1700000000.10, n)
write_spin("my_drive/lidar/roof", xyz, intensity, point_times, spin_time=1700000000.05)
```

### 3. Import the recording

`sly.ImportManager` detects the format, and `upload_dataset` imports into an existing dataset of a Point Cloud Episodes project. Outside an app it needs `TEAM_ID` in the environment and a working folder in `SLY_APP_DATA_DIR`: the input is copied there before the import, so use an empty folder with room for the recording.

```python
import os

from dotenv import load_dotenv

import supervisely as sly

load_dotenv(os.path.expanduser("~/supervisely.env"))  # SERVER_ADDRESS, API_TOKEN
load_dotenv("local.env")  # TEAM_ID, WORKSPACE_ID
os.environ.setdefault("SLY_APP_DATA_DIR", "/tmp/multi-lidar-import")  # ImportManager's working folder

api = sly.Api.from_env()
workspace_id = sly.env.workspace_id()

project = api.project.create(
    workspace_id, "Urban drive", type=sly.ProjectType.POINT_CLOUD_EPISODES, change_name_if_conflict=True
)
dataset = api.dataset.create(project.id, "drive 01")

importer = sly.ImportManager(
    input_data="/data/urban_drive_6_lidars",
    project_type=sly.ProjectType.POINT_CLOUD_EPISODES,
)
print(importer.converter)  # multi_lidar

importer.upload_dataset(dataset.id)

# calibration report: {recording name: [{"lidar": ..., "roll_deg": ..., ..., "applied": ..., "note": ...}]}
for recording, corrections in importer.converter.calibration_reports.items():
    for c in corrections:
        print(recording, c["lidar"], c["roll_deg"], c["pitch_deg"], c["yaw_deg"],
              c["x_cm"], c["y_cm"], c["z_cm"], c["aligned_before_pct"], c["aligned_after_pct"], c["applied"])
```

`ImportManager(input_data, project_type, team_id=None, labeling_interface=..., upload_as_links=False)` also accepts a list of paths, archives, and Team Files paths. The same report is stored with each imported dataset:

```python
for ds in api.dataset.get_list(project.id, recursive=True, include_custom_data=True):
    info = (ds.custom_data or {}).get("multi_lidar")
    if info:
        print(ds.name, info["lidar"], info["mount_corrections"])
```

## Limits

* No automatic own-vehicle mask: parts of your own vehicle visible in a camera (hood, mirrors) can colour points hidden behind them unless a camera `mask` is given.
* Moving objects can still look doubled where lidars capture them at different moments: motion correction fixes the vehicle's own motion, not other objects'.
* Labels are not imported by this format; episodes start empty.
* The refinement fits lidars to each other; cameras keep their given extrinsics.

## Related

* [Multi-lidar fusion use case](https://docs.supervisely.com/use-cases/automotive/multi-lidar-fusion) (user guide)
* [Multi-lidar recordings import format](https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/multi_lidar)
* [Point Clouds and Point Cloud Episodes in the SDK](point-clouds-and-episodes.md)
* [Point Cloud Episode annotation format](../../supervisely-annotation-format/point-cloud-episodes.md)
