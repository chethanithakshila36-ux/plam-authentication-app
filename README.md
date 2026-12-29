# Palm-Based Biometric Authentication System

An educational prototype that enrolls a user's palm and later verifies a claimed identity (1:1 authentication) using **classical digital image processing and computer vision**. No ready-made biometric recognition service is used: palm detection, alignment, preprocessing, feature extraction, template building, matching and threshold calibration are all implemented and evaluated by hand.

> **Educational prototype only.** This is not production-grade identity security. A printed or on-screen palm photo can spoof it, and no liveness (presentation-attack) detection is implemented. Do not use it for real access control.

Built for the **Digital Image Processing** module, NIBM Kandy Innovation Centre (KIC), In-Class Assessment 02.

---

## Features

- **Enrollment** with a unique pseudonymous user ID, hand side, explicit consent, and at least 3 palm images
- **1:1 verification** with three possible outcomes: *Authentication Successful*, *Authentication Failed*, *Invalid Image*
- **Image quality control**: unreadable files, no palm detected, blur, too dark / too bright
- **Palm localization and ROI**: MediaPipe hand landmarks, rotation alignment, fixed 256x256 palm ROI
- **Two complementary feature methods** (palm lines and LBP texture) plus score-level **fusion**
- **Reproducible numeric templates** stored in SQLite (raw palm images are never stored)
- **Explainable decision**: score, threshold and the rule `score >= threshold` are shown on screen
- **Processing stage visualisation**, authentication history (audit log), and template deletion
- **Evaluation** with FAR, FRR, accuracy, confusion matrix, latency, and a strict calibration/test split

---

## Pipeline

```mermaid
flowchart LR
    A[Palm image] --> B[Quality check]
    B --> C[MediaPipe hand landmarks]
    C --> D[Rotation alignment + palm ROI 256x256]
    D --> E[Grayscale -> Gaussian blur -> CLAHE]
    E --> F1[Method A: palm line density]
    E --> F2[Method B: uniform LBP histograms]
    F1 --> G[Z-score standardisation]
    F2 --> G
    G --> H[Cosine similarity vs enrolled template]
    H --> I[Fusion = mean of A and B]
    I --> J{score >= threshold?}
    J -->|yes| K[Authentication Successful]
    J -->|no| L[Authentication Failed]
```

Enrollment and verification share exactly the same preprocessing and feature definitions (parameters are read from `model_config.json`).

### Image processing steps

| Step | Technique | Why |
|---|---|---|
| Palm detection | MediaPipe Hands landmarks (wrist, index/middle/pinky bases) | Finds the palm even when the hand is shifted or rotated |
| Alignment | Rotate so the wrist-to-middle-finger axis points up, then crop a square ROI scaled by palm width | The same palm region is compared every time |
| Grayscale | `cv2.cvtColor` | Palm lines depend on brightness changes, not colour, which reduces skin-tone and lighting colour effects |
| Denoise | Gaussian blur 5x5 | Suppresses sensor noise and fine skin texture |
| Contrast | CLAHE (clip limit 2.0, 8x8 tiles) | Makes creases clearer under uneven lighting |
| Quality control | Laplacian variance (blur), mean brightness | Rejects unusable images before matching |

### Feature methods

**Method A: palm line features.** Black-hat morphology (15x15 ellipse) highlights dark thin creases, Otsu thresholding separates them, closing joins broken lines, and small blobs (area < 40 px) are removed. The binary line map is split into an 8x8 grid and the line density of each cell is used: a **64-dimensional** vector.

**Method B: LBP texture.** Uniform Local Binary Patterns (P=8, R=1) on the CLAHE image. The LBP image is split into an 8x8 grid and a normalised 10-bin histogram is computed per cell: a **640-dimensional** vector.

### Template, matching and threshold

- Features are z-score standardised using statistics computed from the **enrollment images only**.
- A template is the mean of the standardised enrollment vectors (per method).
- Matching uses **cosine similarity**; the final score is the mean of the Method A and Method B similarities (fusion).
- **Convention:** accept when `similarity >= threshold`. Similarity is not a calibrated probability.
- The threshold was calibrated with **leave-one-out on the enrollment images only** (33 genuine and 330 impostor comparisons). The test images were never used for enrollment, standardisation or threshold selection. Because the two score distributions were separable, the threshold is the midpoint of the gap.

---

## Results

Dataset: **11 consenting participants x 5 palm images** (images 1-3 for enrollment, images 4-5 held out for final testing). The same hand was used throughout. The dataset is **not** included in this repository.

Final test: **22 genuine** and **220 impostor** attempts, 0 rejected as invalid.

| Method | Threshold | FAR | FRR | Accuracy |
|---|---|---|---|---|
| A: palm lines | 0.327 | 1.4% (3/220) | 0.0% (0/22) | 98.8% |
| B: LBP texture | 0.455 | 0.0% (0/220) | 18.2% (4/22) | 98.3% |
| **Fusion (A + B)** | **0.347** | **0.0% (0/220)** | **0.0% (0/22)** | **100%** |

Fusion confusion matrix: TP = 22, FN = 0, FP = 0, TN = 220. Mean end-to-end latency: **94.3 ms** per attempt.

Observations:
- Method A produced false accepts; Method B produced false rejects (its threshold sat very close to the lowest calibration genuine score, so photos with slightly different lighting fell below it). Their errors differ, and fusion removed both.
- **These numbers describe a small proof-of-concept dataset.** Zero observed errors does not mean zero error rate: with 22 genuine trials, an upper bound of roughly 14% FRR remains plausible at 95% confidence (rule of three), and the impostor trials reuse the same 22 images against 10 identities each, so they are not independent. Eleven participants, one capture session and one hand side cannot support claims about real-world security.

---

## Tech stack

Python 3.11, OpenCV (contrib), NumPy, scikit-image, MediaPipe Hands, SQLite, Streamlit, pandas, Matplotlib, Jupyter.

## Project structure

```
.
├── palm_core.py                     # core logic: ROI, preprocessing, features, matching, DB
├── app.py                           # Streamlit UI (Enroll, Verify, History, Data & Privacy)
├── run_app.py                       # launcher (imports MediaPipe before Streamlit, see Troubleshooting)
├── palm_auth_experiments.ipynb      # experiments: dataset split, calibration, evaluation, export
├── requirements.txt
├── .gitignore
└── README.md
```

Generated locally and **never committed** (see `.gitignore`): `palm_auth.db`, `norm_params.npz`, `model_config.json`, `participants/`, `outputs/`.

---

## Setup

```bash
# 1. Create and activate a virtual environment (Python 3.11 recommended)
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate      # Linux / macOS

# 2. Install dependencies
pip install -r requirements.txt
```

### Generate the model files (required once)

The app needs `model_config.json`, `norm_params.npz` and `palm_auth.db`. They are produced by the notebook from **your own consented palm dataset**:

1. Arrange images as `participants/<USER_ID>/1.jpg ... 5.jpg` (same hand for every image of a user).
2. Open `palm_auth_experiments.ipynb`, set the dataset path, and run all cells. This builds the templates, calibrates the thresholds, evaluates on the held-out images, and writes the three files above next to `palm_core.py`.
3. Set `HAND_SIDE` in the export cell to the hand you photographed (`left` or `right`).

### Run the app

```bash
python run_app.py
```

Then open the URL shown in the terminal (usually http://localhost:8501).

### Using the app

| Tab | What it does |
|---|---|
| **Register / Enroll** | New user ID, hand side, consent checkbox, upload 3+ images. Unusable images are rejected with a reason. |
| **Verify** | Claim a user ID, upload or capture a palm image. Shows score, threshold, outcome, latency and every processing stage. |
| **History** | Authentication log: attempt ID, user ID, timestamp, score, outcome, duration. No raw images are logged. |
| **Data & Privacy** | Storage policy and permanent deletion of a user's template. |

Handled error cases: unknown user ID, missing template, wrong hand side, corrupted file, no palm detected, blurry image, poor exposure.

---

## Privacy and responsible use

- Obtain informed, freely given consent from every participant, and honour withdrawal and deletion requests.
- Only a numeric template is stored. **Raw palm images are never saved** by the application.
- Use pseudonymous user IDs; no other personal data is collected.
- **Do not publish biometric samples or templates.** The `.gitignore` excludes the dataset, database and model files.
- Known limitations: no authentication or encryption on the local database file, no liveness detection, spoofable with a photo, evaluated on a very small dataset.

## Limitations

- Small, single-session dataset (11 people); results show feasibility, not real-world accuracy.
- ROI quality depends on MediaPipe detecting the hand; extreme angles or partial hands are rejected.
- Method A is sensitive to blur and noisy skin texture; Method B is sensitive to large lighting changes and ROI shift.
- No presentation-attack (spoof) detection and no template encryption.

## Troubleshooting (Windows)

- **`module 'mediapipe' has no attribute 'solutions'`**: install `mediapipe==0.10.21` (newer releases removed the legacy `solutions` API).
- **`DLL load failed while importing _framework_bindings`** when running `streamlit run app.py`: start the app with `python run_app.py`, which imports MediaPipe before Streamlit. If it persists, install the Microsoft Visual C++ Redistributable (x64) and restart.
- **`pyarrow requires NumPy 2.0 or newer`**: keep `numpy==1.26.4` and `pyarrow==17.0.0` as pinned in `requirements.txt`.
- **Two OpenCV packages installed**: uninstall `opencv-python` and keep only `opencv-contrib-python==4.11.0.86`.

## Acknowledgements

Third-party components: OpenCV, NumPy, scikit-image, MediaPipe, Streamlit, pandas, Matplotlib, SQLite.

AI assistance: [state here which AI tools you used and for what, and confirm this was permitted by your lecturer].

## Author

**Chethani Thakshila**, HND in Computing, NIBM Kandy Innovation Centre


## License

For educational use. [Add a license of your choice, e.g. MIT, before making the repository public.]
