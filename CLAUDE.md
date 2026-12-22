# CLAUDE.md

## What this is

RobotPerf (Mayoral-Vilches et al., "RobotPerf: An Open-Source, Vendor-Agnostic, Benchmarking Suite for Evaluating
Robotics Computing System Performance", ICRA 2024): ROS 2 Humble packages that measure latency, throughput and power
of common robotics graphs, plus the results collected on CPUs, GPUs and FPGAs. HEAD `f448b22`.

## Layout

- `benchmarks/<category>/<id>_<name>/` - one ROS 2 package per benchmark: `benchmark.yaml` (description and all
  published results), `launch/trace_*.launch.py` (grey-box, LTTng), `launch/trace_*_auto.launch.py`
  (`ros2_benchmark`, black-box with `TYPE=black` or grey-box with `TYPE=grey`), `launch/analyze_*.launch.py`.
  - `perception/`: a1 rectify + resize (holds the shared `ImageInputComponent` / `ImageOutputComponent`), a2 rectify,
    a3 stereo disparity, a4 depth to point cloud, a5 resize.
  - `localization/` b1-b3 (Isaac ROS, stella_vslam), `control/` c1-c5, `manipulation/` d1-d8, `middleware/` n1-n8,
    `meta/` m1-m7.
- `benchmarks/other/`: `tracetools_benchmark` (LTTng tracepoints), `benchmark_utilities` (`BenchmarkAnalyzer`: trace
  parsing, statistics, tables), `ros2benchmark` (`ros2 benchmark list|report|summary|update`).

In `benchmark.yaml` a latency `value` is the maximum over the images; the mean is in `note`.

## What needs packages that are not in this repository

- `ros-acceleration/image_pipeline` (branch `ros2`): the analysis scripts need its tracepoints
  (`image_proc_resize_cb_init`, header stamps); the upstream Humble `image_proc` does not have them.
- `robotperf/ros2_tracing`, `robotperf/ros2_benchmark`, `robotperf/rosbags`: public.
- Not public: `robotcore_control_ros2` (c2-c5), the `robotcore_control` tracepoints (c1-c5), `robotcore_manipulation_moveit2` (d1-d8, m2-m7), `robotcore-power`
  and `power_msgs` (power; see issue 237).
- Isaac ROS and an NVIDIA GPU: b1-b3 and every `*_auto_gpu` launch file.

## Docker (replication)

- `Dockerfile` (`ros:humble-perception`): clones the public forks at fixed commits, rebuilds `tracetools` with LTTng,
  builds a1, a2, a3 and a5 in `/tmp/benchmark_ws` (path hard-coded in the launch files), bundles the rosbag
  `perception/image`. CPU only.
- `docker/run_demo.py` (default CMD): repeats of each benchmark, grey-box and black-box, interleaved; summary table,
  checks and `[demo] RESULT: PASS|FAIL`. Options `--benchmarks a1 a2 a3 a5`, `--types grey black`, `--repeats N`;
  outputs in `$OUTPUT_DIR` or a temporary folder.
- `docker/check_paper.py`: compares Fig. 2 and the control claim of Section IV-B with the `benchmark.yaml` files.
- `docker/get_image3.sh`: downloads the 2.5 GB rosbag for a3 from the authors' Drive folder.
- `docker/power_msgs/`: three-field stand-in message, so that `MonitorNode` can start. Nothing publishes it.

```bash
docker build -t robotperf:demo .
docker run --rm --shm-size=1g robotperf:demo
docker run --rm robotperf:demo python3 /opt/demo/check_paper.py
```
