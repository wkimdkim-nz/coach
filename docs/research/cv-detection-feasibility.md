# What can be reliably detected from a single phone Clip?

Research for issue #3 (part of the map in #1). Researched 2026-12-11.

**Assumed filming setup:** one phone on a stand, side-on to the Player (camera axis roughly perpendicular to the hitting direction), full body in frame, 30–60 fps, one Player per Clip, groundstrokes.

## TL;DR / recommendation

| Signal | Reliability for this setup | MVP? |
|---|---|---|
| Player pose (2D body keypoints) | **High** for torso, hips, legs, shoulders; **medium** for wrist/elbow at peak swing speed (blur) | **Yes**, the backbone of the pipeline |
| Contact Frame | **Medium-high** if you fuse audio onset with a wrist-speed peak; only about ±1 frame precision is physically possible at 30–60 fps | **Yes** |
| Contact Point (relative to body) | **Medium-high** in the image plane (how far in front, how high); **not observable** in depth (distance out to the side) from one side-on camera | **Yes**, 2D only |
| Ball detection/tracking | **Unproven** for amateur phone footage; strong pretrained models exist, but they were trained on broadcast video | Stretch goal, prototype first |
| Racket pose | **Low-medium**; the only pretrained racket-pose model was trained on broadcast footage, and side keypoints are hard | No |

**Recommendation:**

1. Build the MVP on **2D pose plus audio**, not on ball or racket detection. Use **RTMPose via `rtmlib`** (Apache-2.0, ONNX, no PyTorch needed, fast on CPU). **MediaPipe Pose Landmarker** (Apache-2.0) is an equally valid alternative and can also run in the browser.
2. **Contact Frame** = the audio impact onset, snapped to video frames. Cross-check it against the peak speed of the hitting-side wrist keypoint, and fall back to the wrist peak when the audio is missing or ambiguous.
3. **Contact Point** = the hitting wrist (or a short extrapolation along the forearm) at the Contact Frame. Express it relative to the body: forward offset from the front hip or front foot, and height between hip and shoulder, normalised by torso length. Be honest in the UI that this is a 2D, side-view measure.
4. Treat **ball tracking** (WASB or TrackNetV3, both MIT) as a later improvement for a ball-based Contact Frame and Contact Point. Validate it in a prototype on real Clips first.
5. **Avoid Ultralytics YOLO** (AGPL-3.0; for a hosted web app, the network-use clause would require publishing the source of the whole service unless you buy an Enterprise License). Apache-2.0 and MIT alternatives cover every need here.
6. The analysis has to be Python (ONNX Runtime). This feeds the stack decision in #1. .NET can host ONNX Runtime too, but pre/post-processing code and reference implementations are all Python.
7. CPU-only processing is feasible for pose plus audio (estimated tens of seconds per 10 s Clip). Ball tracking is the part that likely wants a GPU.

Every reliability claim above is inferred from benchmarks on other footage. None of it has been measured on Coach-style Clips. **A prototype on about 10 real Clips is the next step** before committing.

---

## 1. Player pose

### Options

| Model | Keypoints | Accuracy | Speed | License | Notes |
|---|---|---|---|---|---|
| **RTMPose** (MMPose) | 17 (COCO body), 133 (whole-body) | RTMPose-m: 75.8 COCO AP; -l: 76.5; -s: 72.2 | -m: 11.06 ms/crop on an i7-11700 CPU (ONNX Runtime), 2.29 ms on a GTX 1660 Ti (TensorRT FP16) | Apache-2.0 | Top-down: needs a person box from a detector (RTMDet, YOLOX, both Apache-2.0) [1][2] |
| **rtmlib** | wraps RTMPose / RTMO / RTMW / DWPose | same | same; runs on ONNX Runtime, OpenCV or OpenVINO, CPU or GPU, no PyTorch or MMCV | Apache-2.0 | Easiest deployment path for RTMPose [1][3] |
| **MediaPipe Pose Landmarker** | 33 landmarks (includes heel and foot index; also 3D "world" landmarks in metres) | no AP figure published on the solution page | no latency table on the page; lite/full/heavy variants | Apache-2.0 | `VIDEO` mode processes every frame in order and smooths over time; Python, Web, Android, iOS [4][5] |
| **Ultralytics YOLO26-pose** | 17 | 57.2–71.6 mAP(pose 50-95) n→x | n: 40 ms CPU ONNX; x: 565 ms | **AGPL-3.0** or paid Enterprise | Avoid for licensing reasons [6] |

Note: the COCO AP for RTMPose and the mAP-pose for YOLO are different metrics (top-down on GT boxes vs. end-to-end), so they cannot be compared directly.

### How reliable is it on fast swings?

- These models are trained on still images (COCO). The trunk, hips and legs move slowly enough during a groundstroke that **body posture keypoints should be reliable** at 30–60 fps for a single, full-body, side-on Player. This is an inference from the benchmarks; we found no tennis-specific validation of MediaPipe or RTMPose.
- The closest tennis validation we found compared OpenPose and HRNet with marker-based capture on serves, forehands and backhands. The markerless systems showed small biases but **high-frequency artefacts with large random error**, worst for OpenPose [7]. A non-tennis validation found MediaPipe 2D reached ICC 0.85 against OptiTrack [8].
- Practical implication: the **wrist and elbow around contact are the least reliable keypoints**. They are blurred at 30 fps and partly occluded by the racket. Use temporal smoothing (MediaPipe `VIDEO` mode does this; for RTMPose, add a simple filter such as One-Euro or Savitzky–Golay) and use confidence scores to reject bad frames. **60 fps with a fast shutter (good daylight) should be the recommended filming setting.**
- Side-on view means the far arm and leg are self-occluded. For the front of the body (hitting side, towards the camera in a side-on forehand) this is fine; for a backhand from the same tripod position, the hitting arm can be the occluded one. Filming instructions may need a "stand so your hitting arm faces the camera" rule.

## 2. Ball detection and tracking

- **TrackNet** (2019) introduced heatmap-based tracking of the tiny, blurred tennis ball across consecutive frames, using broadcast tennis. Tennis 10-fold cross-validation: 95.3% precision, 75.7% recall, 84.3% F1 [9].
- **WASB** (BMVC 2023, NTT) is a strong baseline across soccer, tennis, badminton, volleyball and basketball. It beat 6 prior methods on 5 datasets. Code is **MIT**, and pretrained **tennis** weights are published for WASB and for TrackNetV2, ResTrackNetV2, MonoTrack, DeepBall and BallSeg [10][11]. It predicts at most one ball per frame (fine for us).
- **TrackNetV3** (badminton shuttle, 2023) is MIT, and its license explicitly covers the pretrained checkpoints [12].
- **RacketVision** (AAAI 2026, MIT code and data) benchmarked RTMDet, YOLO11, WASB and TrackNetV3 for ball tracking. Best tennis result: multi-sport TrackNetV3 with background modelling, 4 frames: precision 0.945, recall 0.880, mean distance error 1.96 px [13][14].
- **Generic detectors** (e.g. COCO "sports ball" in YOLO or RTMDet) are single-frame and struggle with the small, blurred ball. The specialist multi-frame heatmap models above exist for exactly that reason [9][10].

**Feasibility for Coach:** all of these were trained and evaluated on **professional broadcast footage** (high, behind-the-baseline camera, 1080p). A side-on Clip framed on one Player has a different viewpoint, but the ball is larger in frame near contact. Domain transfer is plausible but **unverified**. Expect to fine-tune on a few hundred labelled frames of our own Clips. Near contact, the ball also overlaps the racket and blurs, which is the hardest case for all of these models.

## 3. Racket detection / racket-head localisation

- The only purpose-built option found is **RacketVision**'s RacketPose module: RTMDet box + RTMPose with 5 racket keypoints (top, bottom, handle, left, right). It is MIT-licensed, with weights on Hugging Face [13][14].
- Tennis results: PCK@0.2 89.6, mAP@50 79.4. The paper reports that the **side keypoints are much harder (64.9–80.1% PCK)** because of grip occlusion, **motion blur** and viewing angle [14].
- Training data came from **942 professional broadcasts** [14], so the domain gap is the same as for the ball.
- Verdict: not reliable enough to base MVP Feedback on. A racket-head position could later sharpen the Contact Point (the contact happens on the strings, not at the wrist).

## 4. Contact Frame detection

Physical constraint: ball–racket contact lasts **about 4–5 ms** [15][16], while a frame lasts 16.7 ms at 60 fps and 33 ms at 30 fps. Contact therefore usually falls inside a single frame interval, and **no method can do better than about ±1 frame** from the video alone. That precision is enough for beginner Feedback.

| Approach | How | Strengths | Weaknesses |
|---|---|---|---|
| **Audio impact onset** | Onset or energy-peak detection on the Clip's audio track; optional classifier to tell racket hits from bounces | Sharp, impulsive sound, so precise in time; very cheap (no GPU); ML classification of racket vs. ground impact for tennis has been studied [17]; template matching of spectrogram and power has been proposed for broadcast audio [18] | Neighbouring courts, the bounce, the opponent's hit, wind; phone audio/video sync offset (usually small, but should be checked on real devices); a muted or missing audio track |
| **Wrist-speed peak** | Peak of hitting-wrist keypoint speed from pose | No extra model; always available | Peak hand speed is near contact but not exactly at it; the wrist is the noisiest keypoint at that moment |
| **Ball–racket proximity** | Frame where the ball is closest to the racket head | Most direct | Needs both ball and racket detection, which are the two weakest signals here |
| **Ball direction change** | Frame where the ball's trajectory reverses | Robust if ball tracking works; standard in broadcast analytics | Needs reliable ball tracking just before and after contact, where blur and occlusion are worst |

**Recommendation:** audio onset to pick the candidate impact time, then take the nearest video frame inside a window around the wrist-speed peak. Use the agreement between the two signals as a confidence score. Add ball direction change later if ball tracking proves out.

## 5. Contact Point from 2D keypoints

- With a side-on camera, the image plane contains the **forward/back** axis (along the hitting direction) and the **vertical** axis. These are the two things beginner Feedback mostly needs: "hit further in front" and "hit at waist height".
- The **sideways distance** from the body (how far the arm reaches out) lies along the camera's depth axis and **cannot be measured** from one 2D view. MediaPipe's 3D world landmarks give a monocular depth guess [4], but it should not be trusted for this without validation.
- Suggested definition: at the Contact Frame, take the hitting wrist (or the wrist extrapolated along the elbow→wrist direction by a fixed fraction of forearm length, as a proxy for the racket's sweet spot). Measure:
  - forward offset from the front hip or front ankle, divided by torso length (shoulder-mid to hip-mid);
  - height between hip and shoulder (0 = hip, 1 = shoulder).

  Normalising by body size removes the dependence on camera distance.
- The **Ideal Contact Zone** then becomes a box in those normalised units, which fits the open "Ideal Contact Zone source" question in #1.

## 6. Compute cost per Clip (estimates)

Assume a 10 s Clip at 60 fps = 600 frames, with one Player.

| Stage | CPU (modern x86, ONNX Runtime) | GPU |
|---|---|---|
| Person box (RTMDet-nano/tiny, or every Nth frame plus tracking) | ~5–20 ms/frame (estimate) | ~1–2 ms |
| RTMPose-m | 11 ms/frame [1] | 2.3 ms [1] |
| Audio onset | < 1 s total | n/a |
| **Pose + audio total** | **~10–20 s per Clip** (estimate) | ~2–3 s |
| Ball tracking (WASB/TrackNet, HRNet/U-Net-style heatmaps, multi-frame) | probably 100s of ms/frame, so **minutes** per Clip (estimate, not measured) | ~10–30 ms/frame (estimate) |

The RTMPose figures come from the official table on an i7-11700 [1]. Everything marked "estimate" is our extrapolation and must be measured in the prototype. Budget cloud CPUs (e.g. shared vCPUs on free tiers) will be several times slower than an i7-11700. Since analysis is upload-then-analyse, tens of seconds to a couple of minutes on CPU is acceptable, which keeps the "under ~$20/month" goal (#1) realistic without a GPU.

## 7. Licenses

| Component | License | OK for a hosted app? |
|---|---|---|
| MediaPipe | Apache-2.0 [5] | Yes |
| MMPose / RTMPose | Apache-2.0 [2] | Yes |
| rtmlib | Apache-2.0 [3] | Yes |
| YOLOX (person detector alternative) | Apache-2.0 | Yes |
| WASB-SBDT (code) | MIT [11]; weights are on Google Drive with no separate terms stated | Yes (check weights' terms) |
| TrackNetV3 | MIT, explicitly covers checkpoints [12] | Yes |
| RacketVision (code, data, models) | MIT [13] | Yes (but its data are YouTube broadcast frames) |
| **Ultralytics YOLO (v8/11/26, incl. pose)** | **AGPL-3.0** or paid Enterprise License [6] | **Avoid**: AGPL §13 extends source-disclosure duties to users interacting over a network |

## Open questions for the prototype

1. Wrist keypoint stability at contact on real 30 vs. 60 fps phone Clips (RTMPose-m vs. MediaPipe heavy).
2. Audio onset precision and A/V offset on a couple of phone models; false triggers on a busy public court.
3. Does pretrained WASB or TrackNet tennis weights find the ball near contact in side-on Clips without fine-tuning?
4. Measured CPU time per Clip on the actual target host.

## Sources

Sources 7, 8, 16, 17 and 18 were checked via abstracts or search summaries only, not the full text.

1. MMPose RTMPose project README (model table, CPU/GPU latency, rtmlib): https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose
2. MMPose repository (Apache-2.0): https://github.com/open-mmlab/mmpose
3. rtmlib repository (Apache-2.0, via GitHub API): https://github.com/Tau-J/rtmlib
4. MediaPipe Pose Landmarker guide: https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker
5. MediaPipe repository (Apache-2.0): https://github.com/google-ai-edge/mediapipe
6. Ultralytics repository (AGPL-3.0 / Enterprise; YOLO26-pose table): https://github.com/ultralytics/ultralytics
7. Evaluation of a markerless motion capture system for tennis strokes (Univ. of Bath): https://researchportal.bath.ac.uk/en/publications/evaluation-of-a-markerless-motion-capture-system-for-measuring-me/
8. Reliability assessment of markerless technologies in biomechanical motion analysis (PMC): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12833419/
9. Huang et al., "TrackNet", arXiv:1907.03698: https://arxiv.org/abs/1907.03698
10. Tarashima et al., "Widely Applicable Strong Baseline for Sports Ball Detection and Tracking", BMVC 2023, arXiv:2311.05237: https://arxiv.org/abs/2311.05237
11. WASB-SBDT repository and MODEL_ZOO.md (MIT; tennis weights): https://github.com/nttcom/WASB-SBDT
12. TrackNetV3 repository and LICENSE (MIT incl. checkpoints): https://github.com/qaz812345/TrackNetV3
13. RacketVision repository (MIT): https://github.com/OrcustD/RacketVision
14. RacketVision paper, AAAI 2026, arXiv:2511.17045: https://arxiv.org/html/2511.17045v3
15. Rod Cross, Physics of Tennis (impact ~5 ms): https://physics.usyd.edu.au/~cross/tennis.html
16. Hamori, "Contact at 10,000 frames" (forehand contact ~4.3 ms): https://old.tennisplayer.net/members/biomechanics/paul_hamori/10000_frames/contact
17. "Tennis Timing Assessment by a Machine Learning-Based Acoustic Detection System: A Pilot Study" (PMC): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11843912/
18. Zienowicz, Hunter, Shihab, spectrographic template matching for salient sound events (IOA): https://www.ioa.org.uk/system/files/proceedings/k_zienowicz_g_hunter_a_shihab_the_use_of_spectrographic_template_matching_to_identify_and_classify_salient_sound_events.pdf
