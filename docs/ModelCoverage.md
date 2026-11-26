# Model Coverage

What `deep-infer` runs today, and which externally validated models it can
reuse. Status words used below:

| Status | Meaning |
| --- | --- |
| Verified | Ran end-to-end through this repo's pipeline on the stated input. |
| Wired | Code path exists; no end-to-end run recorded here yet. |
| Planned | Not wired; the reuse route is known. |

`--model_type` selects one of three pipeline paths. The full upstream
task inventory (dozens of types) lives in
[generated/supported-model-types.md](generated/supported-model-types.md) —
auto-synced from `neuriplo-tasks` by
`python scripts/sync_supported_model_types.py` — but only the rows below
are reachable through `deep-infer`.

## Pipeline paths

| `--model_type` | DeepStream path | Postprocessor | Result type | Config | Status |
| --- | --- | --- | --- | --- | --- |
| `yolov8` | nvinfer built-in parsing (`network-type=0`) → object metadata | — (reads `NvDsObjectMeta`) | `Detection` | `configs/yolov8_config.txt` | Verified |
| `yolo_pose` | Raw tensors (`network-type=100`, `output-tensor-meta=1`) → OSD probe | `YoloPosePostprocessor` + built-in top-N decoder (`[batch, 300, 57]`) | `PoseEstimation` | `configs/yolo26_pose_config.txt` | Verified on `people-walking.mp4` |
| `rfdetr_segmentation` | Raw tensors (`network-type=100`, `output-tensor-meta=1`) → OSD probe | `RfDetrSegmentationPostprocessor` (shape-resolved `dets`/`labels`/`masks`) | `InstanceSegmentation` | `configs/rfdetr_segmentation_config.txt` | Verified on `people-walking.mp4` |

Run them with `./scripts/docker/run_yolo_detection.sh`,
`./scripts/docker/run_yolo_pose.sh`, and
`./scripts/docker/run_rfdetr_segmentation.sh` (each takes the `x86-ds9.1`
or `jetson-ds9.1` platform argument). Pose/segmentation ONNX files come
from `./scripts/setup/export_models.sh` (`pose` → `models/yolo26s-pose.onnx`,
`seg` → `models/rfdetr_seg_small.onnx`); nvinfer builds the TensorRT
`.engine` from `onnx-file` on the deployment GPU, so engines are never
copied between machines.

## Further reading

- [Supported model types](generated/supported-model-types.md) (generated)
- [Getting started](guides/GettingStarted.md)
- [Jetson setup](guides/JetsonSetup.md)
