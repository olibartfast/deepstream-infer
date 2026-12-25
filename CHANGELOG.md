# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3] - 2026-12-25

### Changed
- Migrated to `neuriplo-tasks` `v0.10.0`: pose postprocessor header, result type (`HumanPose2D`), tests, API conformance snippet, docs, and generated model docs updated for the `HumanPoseEstimation2D` rename.

## [0.1.2] - 2026-12-15

Dependency updates and model-coverage docs; no runtime behavior change.

### Added
- Model coverage docs:
  `scripts/sync_supported_model_types.py` syncs the `neuriplo-tasks`
  `TaskFactory` inventory into `docs/generated/supported-model-types.md`
  (CI enforces `--check`), and hand-written `docs/ModelCoverage.md` maps
  each `--model_type` to its DeepStream path, postprocessor, and result
  type.

### Changed
- Pinned `neuriplo-tasks` to `v0.9.0` in `versions.env` (was `v0.8.5`).
  Includes the `v0.8.3`–`v0.8.5` fixes (shape-based RF-DETR output
  resolution, RT-DETR layout recovery, YOLO NMS-free decoding, `YOLO26`
  end-to-end pose) plus upstream `v0.9.0` additions: gaze estimation,
  monocular 3D detection, LightGlue/FlexGlue keypoint-matching decoders,
  Depth Anything 3, and V-JEPA 2 / VideoPrism / PE Video classification.
  Those tasks are inventory-only here; the reachable `--model_type` rows
  are unchanged. The sole upstream breaking change — removal of the
  optional OpenCV interop adapter (`vision-opencv`, off by default) —
  does not affect this repo, which links only the core `neuriplo-tasks`
  target, and the `YoloPosePostprocessor` /
  `RfDetrSegmentationPostprocessor` APIs used here are unchanged.
- DeepStream baseline packages updated to 9.1.1
  (`deepstream-9.1_9.1.1-1_{amd64,arm64}.deb`, hosted on NVIDIA's
  DeepStream v9.1.0 GitHub release). The 9.1.1 packages install to
  the same `deepstream-9.1` directory and there is no
  `9.1.1-triton-multiarch` NGC image, so
  `DEEPSTREAM_BASELINE_VERSION`, derived `DEEPSTREAM_DIR`s, and NGC
  image tags remain at 9.1.

## [0.1.1] - 2026-10-11

Test suite and testability seams; no runtime behavior change for valid inputs.

### Added
- C++ unit-test suite: 74 GoogleTest cases (`tests/`, `BUILD_TESTING=ON`,
  `gtest_discover_tests`) covering utils, config, CLI parsing, logger, label
  files, and tensor postprocessing; wired into CI.
- `deep-infer-core` static library, so tests link production code instead of
  recompiling sources.
- `ConfigManager::ParseCommandLine` overload returning
  `ParseResult{config, help_requested}` with a caller-supplied output stream
  and logger; the library never calls `exit`.
- Host-pure tensor API (`HalfToFloat`, model-type classifiers,
  `DecodeYoloPoseTopN`, `PostprocessTensors`) compiled into the core library
  with or without DeepStream.
- `Logger` output-sink and clock injection (`SetOutputStream`, `SetClock`)
  with identical defaults.
- GoogleTest pinned in `versions.env` (`GOOGLETEST_VERSION v1.15.2`), fetched
  only for test builds.
- Opencode agent roles (orchestrator, planner, architect, reviewer,
  implementer) under `.opencode/agent/`.

### Changed
- `TensorPostprocess.cpp` moved from the executable into `deep-infer-core`;
  `DeepStreamPipeline` reuses the shared model-type classifier.
- Malformed numeric CLI options now throw `ConfigError` naming the option
  instead of leaking `stof`/`stoi` exceptions.
- `GenerateRandomColors` uses a function-local `mt19937(42)` engine; the
  deterministic color sequence differs from previous builds and the global
  RNG is no longer touched.
- `scripts/check_dependency_pins.sh` accepts `GIT_TAG` lines resolving from
  any approved pin variable and validates `GOOGLETEST_VERSION` as a release
  tag.

### Fixed
- `CMakeLists.txt` referenced a non-existent `tests/` directory when
  `BUILD_TESTING=ON`; the suite now exists.
- The OpenCV `libjbig` whole-archive workaround (INTERFACE target
  `deep-infer-jbig`) now applies to the test binary as well as the
  executable.

## [0.1.0] - 2026-10-11

First tagged release.

### Added
- DeepStream inference application (C++17, CMake) with a GStreamer pipeline for
  file, camera, and RTSP inputs, plus optional tracking, analytics, display, and
  frame output.
- Object detection through `nvinfer`, with results exposed as
  `neuriplo_tasks::Detection`.
- RF-DETR instance segmentation and YOLO26 pose estimation, decoded from raw
  output tensors by the neuriplo-tasks postprocessors.
- Stub pipeline fallback, so the project builds without DeepStream and reports
  the limitation at runtime.
- Docker build and run scripts with Jetson and x86_64 profiles for DeepStream
  9.0 and 9.1, and auto-detection that prefers 9.1.
- DeepStream 9.1 agent skills under `skills/`.
- `versions.env` as the single source of truth for dependency versions and
  base images, shared by CMake (`cmake/LoadDependencyVersions.cmake`) and the
  Docker scripts, with `-D` and environment overrides.
- `scripts/check_dependency_pins.sh` to verify that every consumer agrees with
  `versions.env`; it runs in CI.
- Toolchain minimum checks (CUDA, OpenCV, GStreamer), switchable with
  `-DDEEPINFER_ENFORCE_TOOLCHAIN=OFF` for stub-only builds.
- GitHub Actions CI that builds the stub pipeline and smoke-tests `--help`.
- Getting-started and Jetson setup guides.
- `VERSION` file read by CMake as the project version.

### Changed
- DeepStream 9.1 is the baseline; 9.0 remains a supported fallback.
- neuriplo-tasks (formerly vision-core) is pinned to `v0.8.2` in
  `versions.env` and fetched shallowly, instead of tracking `master`.

### Fixed
- The debug counter reports every result type (segmentation, pose, detection).

[Unreleased]: https://github.com/olibartfast/deepstream-infer/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/olibartfast/deepstream-infer/releases/tag/v0.1.3
[0.1.2]: https://github.com/olibartfast/deep-infer/releases/tag/v0.1.2
[0.1.1]: https://github.com/olibartfast/deep-infer/releases/tag/v0.1.1
[0.1.0]: https://github.com/olibartfast/deep-infer/releases/tag/v0.1.0
