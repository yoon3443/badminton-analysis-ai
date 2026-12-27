# Badminton Analysis AI

A computer vision and machine learning project for analyzing doubles badminton match videos.

**Status:** Planning — implementation has not started.

## 1. Project Goal

Develop a local video analysis system that helps recreational and competitive doubles players review their movement, positioning, coordination, shot patterns, and tactical decisions. The long-term goal is to train a custom neural network for badminton shot classification and integrate its predictions into an AI coaching system.

## 2. Initial Scope

- Doubles matches with four players and two teams.
- Prerecorded video from one stationary camera positioned behind the court.
- Full-court visibility; 1080p and 60 FPS preferred.
- Offline analysis on a local computer without external AI APIs.
- Two-dimensional court coordinates and approximate movement measurements.

The first version (MVP) will analyze player positions, movement paths, partner spacing, and basic formations. Shuttlecock tracking, shot classification, and AI coaching are later milestones.

Out of initial scope: singles, moving cameras, live analysis, automatic scoring, and accurate 3D motion reconstruction.

## 3. System Architecture

```text
Match Video
    |
Video Processing
    |
Court Calibration + Player Detection
    |
Four-Player Tracking + Team Identification
    |
Court Coordinates and Movement Data
    |
    +--> Movement / Formation / Rotation Analysis (MVP)
    |
    +--> Pose Estimation
    |
    +--> Shuttlecock Tracking and Shot Events
             |
         Shot Attribution + Custom Neural Network
             |
         Individual and Team Analysis
             |
         Visualization and AI Coaching
```

## 4. Development Roadmap

Complete each phase before expanding the project's scope. Store sample outputs and document known errors at each milestone.

### Phase 0 — Planning and Setup

- [X] Create a Git repository and write the README.
- [X] Set up Python, a virtual environment, and basic dependencies.
- [ ] Prepare a short doubles video that can be used for development.
- [ ] Define the first camera setup and expected output.

**Deliverable:** A reproducible development environment and one permitted test video.

### Phase 1 — Video Processing

- [ ] Load and display a video.
- [ ] Read its frame rate, resolution, duration, and frame count.
- [ ] Extract individual frames and timestamps.
- [ ] Save annotated output videos.
- [ ] Handle missing or unreadable video files.

**Deliverable:** A program that reads a match video, extracts frames, and saves a playable output video.

### Phase 2 — Court Calibration

- [ ] Manually select at least four non-collinear court landmarks.
- [ ] Define known court-plane coordinates in meters.
- [ ] Calculate a homography between image and court coordinates.
- [ ] Visualize a top-down court.
- [ ] Check calibration against additional court landmarks.
- [ ] Investigate automatic court detection after manual calibration works.

**Deliverable:** A calibrated 2D court map with measured landmark error.

### Phase 3 — Player Detection and Tracking

- [ ] Detect players using a pretrained person detector.
- [ ] Exclude spectators and people on adjacent courts.
- [ ] Assign consistent IDs to the four players.
- [ ] Identify the two teams; allow manual correction.
- [ ] Estimate foot locations and project them onto the court.
- [ ] Handle missed detections, overlapping players, and ID switches.
- [ ] Save player coordinates and confidence over time.

**Deliverable:** Annotated video with four tracked player IDs and timestamped court positions. Missing or uncertain observations must be marked rather than treated as reliable measurements.

### Phase 4 — Doubles Movement and Formation Analysis (MVP)

- [ ] Smooth noisy player trajectories without filling long tracking gaps.
- [ ] Generate individual movement paths and heatmaps.
- [ ] Estimate distance traveled and movement speed.
- [ ] Calculate partner spacing and relative position.
- [ ] Classify front-back, side-by-side, and transitional formations using geometric rules.
- [ ] Detect candidate position exchanges between partners.
- [ ] Visualize formation changes and approximate court coverage.
- [ ] Compare results with manually reviewed video intervals.

**Deliverable:** A basic match analysis report containing player movement, partner spacing, and a formation timeline.

**MVP completion criteria:** For a short, fixed-camera doubles clip, produce an annotated video, a top-down court visualization, and reproducible four-player movement and formation statistics. Report tracking errors and uncertain intervals.

### Phase 5 — Multi-Player Pose Estimation

- [ ] Estimate body keypoints for each player.
- [ ] Associate keypoints with existing player IDs.
- [ ] Extract joint angles, body orientation cues, and movement features.
- [ ] Evaluate keypoint reliability during occlusions.
- [ ] Visualize pose data alongside player tracks.

**Deliverable:** Timestamped 2D pose features associated with player IDs. Do not present approximate 2D measurements as accurate 3D biomechanics.

### Phase 6 — Shuttlecock Tracking and Shot Events

- [ ] Evaluate a badminton-specific shuttlecock tracking model.
- [ ] Track shuttlecock positions through consecutive frames.
- [ ] Handle motion blur, occlusion, and missing observations.
- [ ] Detect candidate racket-contact events.
- [ ] Associate shot events with the most likely player using pose, proximity, and temporal context.
- [ ] Mark ambiguous shot events as unknown.

**Deliverable:** A shuttlecock trajectory and a timestamped list of candidate shot events with confidence estimates.

### Phase 7 — Dataset Preparation

- [ ] Define a consistent shot taxonomy (initially a small set of classes such as clear, drop, smash, and drive).
- [ ] Collect videos with permission for the intended use.
- [ ] Annotate shot type, player ID, and event timing.
- [ ] Create labeled clips and motion-feature sequences.
- [ ] Document class balance, annotation rules, and limitations.
- [ ] Split training, validation, and test sets by match or recording session to reduce data leakage.

**Deliverable:** A documented, versioned dataset with independent evaluation splits.

### Phase 8 — Custom Neural Network

- [ ] Define inputs and outputs for shot classification.
- [ ] Build a simple baseline classifier.
- [ ] Implement and train a custom temporal neural network in PyTorch.
- [ ] Compare candidate approaches (e.g., MLP baseline, 1D CNN, LSTM).
- [ ] Evaluate per-class precision, recall, macro-F1, and a confusion matrix.
- [ ] Review failure cases on unseen matches.
- [ ] Save model weights, training configuration, and evaluation results.

**Deliverable:** A trained shot classifier evaluated on matches not used during training.

### Phase 9 — Tactical Analysis and AI Coaching

- [ ] Combine movement, formation, pose, and shot data.
- [ ] Analyze attacking and defensive positioning in the context of rallies.
- [ ] Analyze rotation timing and partner coordination.
- [ ] Identify recurring patterns and potential weaknesses.
- [ ] Produce evidence-based feedback linked to video timestamps.
- [ ] Validate recommendations through manual review or feedback from experienced players.

**Deliverable:** Individual and team reports containing interpretable statistics and qualified coaching suggestions.

### Phase 10 — User Interface and Integration

- [ ] Build a simple local interface for selecting match videos.
- [ ] Display annotated playback, court maps, charts, and event timelines.
- [ ] Allow users to correct uncertain player IDs and events.
- [ ] Export analysis results.
- [ ] Test the full pipeline on different match recordings.
- [ ] Document installation, usage, performance, and limitations.

**Deliverable:** A usable local application for doubles badminton video analysis.

## 5. Proposed Technology Stack

| Technology | Purpose | Phase |
|---|---|---|
| Python | Main programming language | 0 |
| Git / GitHub | Version control | 0 |
| OpenCV | Video processing and homography | 1–2 |
| NumPy | Numerical computation | 1–4 |
| YOLO (candidate) | Player detection | 3 |
| ByteTrack (candidate) | Multi-object tracking | 3 |
| Matplotlib | Court maps, paths, heatmaps, and charts | 2–4 |
| Multi-person pose model (TBD) | Body keypoint estimation | 5 |
| TrackNet-style model (candidate) | Shuttlecock tracking | 6 |
| PyTorch | Custom neural network training | 8 |
| UI framework (TBD) | Local analysis interface | 10 |

Model choices are provisional. Evaluate accuracy, computational requirements, and licensing before selecting final dependencies.

## 6. Proposed Project Structure

Start with only the README, configuration files, main script, and data/output directories. Create additional modules as their phases begin.

```text
badminton-analysis-ai/
├── README.md
├── .gitignore
├── requirements.txt
├── main.py
├── configs/
├── data/
│   ├── videos/
│   └── annotations/
├── src/
│   ├── video_processing.py
│   ├── court_calibration.py
│   ├── player_detection.py
│   ├── player_tracking.py
│   ├── movement_analysis.py
│   ├── formation_analysis.py
│   ├── pose_estimation.py
│   ├── shuttle_tracking.py
│   └── shot_classification.py
├── models/
├── training/
├── tests/
└── output/
```

## 7. Data and Output Format

Planned intermediate data:

| Field | Description |
|---|---|
| frame_id | Video frame index |
| timestamp_s | Video timestamp in seconds |
| player_id | Persistent player identifier |
| team_id | Team identifier |
| image_x, image_y | Estimated foot location in pixels |
| court_x_m, court_y_m | Estimated position on the court in meters |
| confidence | Detection or tracking confidence |
| valid | Whether the observation is usable |

Planned outputs:

- Annotated match video (MP4).
- Player positions and statistics (CSV).
- Court maps and heatmaps (PNG).
- Formation and event timelines (CSV or JSON).
- Match analysis report (format TBD).

## 8. Evaluation

| Component | Evaluation |
|---|---|
| Court calibration | Error at manually annotated court landmarks |
| Player tracking | Detection misses, ID switches, and position error |
| Formation analysis | Agreement with manually labeled video intervals |
| Pose estimation | Keypoint visibility and error on reviewed frames |
| Shuttlecock tracking | Localization error and missed detections |
| Shot classification | Per-class precision, recall, macro-F1, and confusion matrix |

Set numerical acceptance thresholds after collecting and reviewing representative videos. Track accuracy separately from processing speed.

## 9. Privacy and Limitations

- Use recordings and training data with appropriate permission.
- Keep raw videos, personal information, and model weights out of Git unless explicitly approved and suitable for distribution.
- Process videos locally by default.
- A single camera cannot reliably recover full 3D motion.
- Occlusions, camera perspective, lighting, and motion blur can reduce accuracy.
- Formation labels do not, by themselves, establish whether a team is attacking or defending.
- Coaching feedback is advisory and should be supported by observable video evidence.

## 10. Next Steps

1. Create the repository and commit this README.
2. Prepare the Python virtual environment.
3. Install OpenCV and NumPy.
4. Prepare a 10–30 second doubles match clip.
5. Begin Phase 1: Video Processing.

## Dataset

### Badminton Stroke Recognition Dataset

- Source: Mendeley Data
- Version: 2
- Published: December 14, 2026
- Total Videos: 872
- Number of Classes: 12
- Dataset Size: 1.56 GB
- Annotation: Video-level classification
- License: CC BY 4.0
- DOI: 10.17632/3sp4xntp34.2
- URL: https://data.mendeley.com/datasets/3sp4xntp34/2

### Action Classes

| ID | Class |
|---|---|
| 0 | Forehand Clear |
| 1 | Forehand Drive |
| 2 | Forehand Drop |
| 3 | Forehand Lift |
| 4 | Forehand Net Shot |
| 5 | Forehand Smash |
| 6 | Backhand Clear |
| 7 | Backhand Drive |
| 8 | Backhand Drop |
| 9 | Backhand Lift |
| 10 | Backhand Net Shot |
| 11 | Defence |

### Dataset Preparation

- [x] Identify a publicly available dataset.
- [x] Download and extract the dataset.
- [ ] Count videos in each action class.
- [ ] Inspect video formats, resolutions, FPS, and durations.
- [ ] Identify corrupted or duplicate videos.
- [ ] Verify action labels.
- [ ] Extract video frames.
- [ ] Extract player pose and movement features.
- [ ] Split the dataset into training, validation, and test sets.
- [ ] Document dataset limitations.

### Dataset Limitations

- Videos contain different camera angles and recording conditions.
- Labels are provided at the video level rather than individual frames.
- Player identities and exact shot timestamps are not guaranteed.
- Additional full-match recordings are required for doubles
  formation and strategy analysis.
- Third-party footage may require additional permissions
  before redistribution.

## Intended Use

This project is developed for personal learning,
non-commercial research, and badminton performance analysis.

Raw video datasets will not be redistributed.
Third-party materials must be used in accordance
with applicable licenses and permissions.