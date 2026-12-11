# Can .NET carry the video-analysis pipeline, or does it need a Python worker?

Research for [#4](https://github.com/wkimdkim-nz/coach/issues/4), part of the map [#1](https://github.com/wkimdkim-nz/coach/issues/1). Checked 2026-12-11 against primary sources (linked inline).

## Short answer

**Yes, .NET can carry it: inference and decoding work fine in C#.** The cost is in the parts around inference: model choice, export, and the pre/post-processing that Python libraries give you for free.

**Recommendation: option (b), a .NET API with a small Python analysis worker.** Python handles frames to keypoints and ball position to Contact Frame. .NET handles everything the Player touches: accounts, Clips, jobs, Feedback. Keep the worker's contract narrow (Clip in, analysis JSON out) so it can later be ported to (a) if the models settle and the owner wants one language.

If the owner strongly wants a single .NET codebase, (a) is viable **only with YOLO-pose + YOLO-detect exported to ONNX**, and it ties you to Ultralytics' AGPL-3.0. See "Licensing" below.

## What the pipeline needs

Upload-then-analyze only (map #1). For each Clip: decode frames, run pose estimation (wrist and body keypoints), detect the ball, find the Contact Frame, compute the Contact Point against the Ideal Contact Zone, and render a visual. Throughput needs are tiny: a handful of users, offline jobs, CPU is acceptable.

## Building blocks, by fact

| Concern | .NET | Python |
|---|---|---|
| Inference runtime | ONNX Runtime NuGet packages: `Microsoft.ML.OnnxRuntime` (CPU; Win/Linux/Mac), `Microsoft.ML.OnnxRuntime.Gpu` (CUDA), `.DirectML` (Windows). Tensors go through `OrtValue`, read back with `GetTensorDataAsSpan<float>()`. ([ORT C# docs](https://onnxruntime.ai/docs/get-started/with-csharp.html)) | Same ORT, or the native framework (PyTorch / MediaPipe / Ultralytics) directly. |
| MediaPipe Pose Landmarker | **No .NET API.** Official targets are Python, Web/JS, Android, iOS, and Flutter. Models ship as `.task` bundles (lite/full/heavy) with a `VIDEO` mode for decoded frame sequences. ([MediaPipe docs](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker)) No official ONNX export: community conversions only. | `pip install mediapipe`, one call per frame. |
| YOLO (detect + pose) | Ultralytics exports to ONNX with `format='onnx'`. `nms=True` **embeds NMS in the graph**, so C# never has to write NMS. Pose models export. ([Ultralytics export](https://docs.ultralytics.com/modes/export/)) A C# wrapper exists: [YoloSharp](https://github.com/dme-compunet/YoloSharp) (ORT-based; detect/pose/segment/OBB/classify; CPU and GPU packages; AGPL-3.0). | `ultralytics` package, native. |
| RTMPose | ONNX models downloadable. MMDeploy SDK has Python, C++ and **C#** API examples. `rtmlib` (Python) runs it on ORT without PyTorch/MMCV. ([RTMPose README](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose)) Using raw ONNX from C# means writing the SimCC keypoint decoding and the affine crop/warp yourself. | `rtmlib`: a few lines. |
| Video decoding | [OpenCvSharp](https://github.com/shimat/opencvsharp) (Apache-2.0). Runtime packages for Linux x64/arm64 and macOS x64/arm64. The full and headless Linux packages include video I/O with **FFmpeg statically linked**; "slim" packages drop video I/O. Lower level: [FFmpeg.AutoGen](https://github.com/Ruslan-B/FFmpeg.AutoGen) (MIT, unsafe generated bindings; you supply FFmpeg libs; maintainer announced moving to a "semi-managed model"). | `opencv-python` / PyAV. The most common path in CV examples. |

## Option comparison

### (a) .NET end-to-end

- **Model availability:** good for YOLO (pose + ball detect) via ONNX with embedded NMS. RTMPose works but needs hand-written decoding. MediaPipe effectively out.
- **Pre/post-processing effort:** moderate. Letterbox resize, normalisation, HWC→CHW, keypoint/score extraction from output tensors. NMS is avoidable via `nms=True`. Each piece is roughly 50-150 lines of C#, but every new model means re-porting what the Python reference code does. Debugging tensor-layout bugs without numpy/matplotlib is slower.
- **Video decoding:** solved by OpenCvSharp's Linux runtime package (bundled FFmpeg).
- **GPU:** ORT CUDA package available, but not needed at this scale. CPU is fine.
- **DX:** one language and one deployable, which is the owner's preference. But the experiment loop (try a model, eyeball keypoints, tune Contact Frame heuristics) is clearly slower than in a notebook. Most tutorials, papers and sample code are Python.
- **Deployment/cost:** simplest: one container. Fits easily under $20/month.

### (b) .NET API + Python worker  **(recommended)**

- **Model availability:** everything (MediaPipe, RTMPose via rtmlib, Ultralytics, future models) with zero porting.
- **Pre/post-processing:** library-provided.
- **Video decoding:** OpenCV/PyAV, standard.
- **DX:** two languages, but the seam matches the job flow the map already plans ("upload → analysis → Feedback" async pipeline). The worker can be prototyped in a notebook and wrapped later. The .NET side stays idiomatic: EF Core, auth, API, React BFF.
- **Deployment/cost:** two containers plus a queue. The queue can be minimal: a DB-backed jobs table polled by the worker, or Postgres `LISTEN/NOTIFY`, or a plain HTTP callback. No broker is needed at this scale. The worker can stop when idle. For example, Fly Machines bill only rootfs ($0.15/GB/month) while stopped; a shared-cpu-2x 2GB runs $13.39/month always-on and a 1x 1GB $6.70 ([Fly pricing](https://docs.fly.io/about/pricing)). Serverless jobs (e.g. Cloud Run jobs, which scale to zero) are another fit. Verify the free-tier figures on the live [Cloud Run pricing page](https://cloud.google.com/run/pricing): the fetched page did not render them.

### (c) Python throughout (FastAPI)

- Best fit for the CV work, one language, one deployable, cheapest to run.
- Costs the owner's .NET preference for the whole product surface (auth, data, API). That is the part where .NET's strengths (EF Core, ASP.NET Identity, typed API) matter most and CV matters least.
- A fine choice if the owner is indifferent. Given the stated lean, (b) keeps .NET where it shines.

## Licensing (affects (a) most)

Ultralytics YOLO is **AGPL-3.0** ([LICENSE](https://github.com/ultralytics/ultralytics/blob/main/LICENSE)), and so is YoloSharp. A network-served app using them is expected to publish its source, or buy an Ultralytics enterprise licence. For an open personal/portfolio repo this is probably acceptable, but record it. Option (a) leans hardest on YOLO because it is the only family with a smooth ONNX + C# story. (b)/(c) can choose Apache-licensed RTMPose (OpenMMLab) or MediaPipe (Apache-2.0) for pose instead.

## Trade-offs, honestly

- The .NET preference costs little in (b): the CV slice is maybe 10-20% of the code, and it is the slice most likely to churn during feasibility work.
- (a) is not a dead end. Once models and heuristics are frozen, porting a small, tested Python worker to C# + ORT is a contained task. Keep the worker contract (input: Clip URL; output: per-frame keypoints, ball boxes, Contact Frame index, Contact Point) stable so this stays open.
- (a) would be preferable if: the project must be single-language for portfolio reasons, YOLO-pose turns out sufficient, and AGPL is acceptable.

## Open questions for later tickets

- Which pose model is accurate enough on side-on beginner Clips (YOLO-pose vs. RTMPose vs. MediaPipe)? This is a prototype question; Python makes that comparison cheap.
- Ball detection: a generic COCO "sports ball" class vs. a tennis-specific model. That affects whether a custom-trained model, and hence Python training tooling, is needed anyway.
- Hosting choice and queue mechanism (map: "Processing pipeline shape").
