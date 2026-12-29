# Palm-Based Biometric Authentication

A Streamlit app that verifies a claimed identity from a photo of a person's palm, using interpretable digital image processing. Built for the Digital Image Processing module (In-Class Assessment 02), HND in Computer Science with Artificial Intelligence, NIBM Kandy Innovation Centre.

> **Educational prototype only.** It has no liveness detection and must not be used for real access control.

## Features

- Enrolment from at least three images of the same palm
- One-to-one verification: *Authentication Successful*, *Authentication Failed* or *Invalid Image*
- Image upload (JPG/PNG) or webcam capture
- Quality checks for palm size, sharpness, brightness and clipped pixels
- Preprocessing explorer showing intermediate outputs
- Encrypted templates, admin passcode, attempt history with CSV download, and user deletion

## How it works

1. **Locate:** MediaPipe Hand Landmarker finds 21 hand landmarks. It is not used for identity matching.
2. **Align and crop:** the palm is rotated upright and cropped to a 128×128 region of interest (ROI).
3. **Preprocess:** grayscale, 3×3 median filter, CLAHE and normalisation.
4. **Extract features:** Gabor competitive code (palm line orientation) or LBP grid histogram (skin texture).
5. **Match:** the smallest distance to the user's templates is compared with a calibrated threshold.

The app currently uses the Gabor competitive code.

## Results

Evaluated on the right hands of 11 participants (55 images): 3 per person for enrolment, 1 for calibration and 1 for testing.

| Test set (11 genuine, 110 impostor) | Gabor competitive code | LBP |
|---|---|---|
| False Accept Rate | 0.00% | 9.09% |
| False Reject Rate | 0.00% | 9.09% |
| Accuracy | 100.00% | 90.91% |
| Mean processing time per trial | 346 ms | 343 ms |

**Read these with care.** The dataset is very small. Zero errors in 11 genuine trials still allows a false reject rate of up to about 27% (95% upper bound, rule of three).

## Tech stack

Python, OpenCV, NumPy, scikit-image, MediaPipe, Streamlit, SQLite, cryptography, pandas, Pillow, Matplotlib

Then:

1. Set up the admin passcode.
2. Register a user and enrol at least three palm images.
3. Run calibration on your own dataset.
4. Verify with a new palm image.

## Project structure

```
palm/
  acquisition, detector      image decoding and hand landmarks
  roi, quality, preprocess   aligned crop, quality gate, enhancement
  features, pipeline         feature methods and settings signature
  service                    enrolment and verification rules
  storage                    SQLite, encryption, passcode, logs
  evaluation                 calibration, testing and plots
```

## Privacy and security

- Participants must give consent before a template is stored.
- The app does not save or log raw palm images.
- Attempt logs are removed after 90 days.
- Datasets, templates, keys and local configuration are git-ignored.

## Limitations

- A printed or on-screen palm may be accepted.
- The encryption key is stored on the same computer as the database.
- There is no attempt rate limit.
- Perspective tilt is not corrected.
- Only right hands were evaluated.

## Future work

More participants across separate sessions, presentation attack detection, rate limiting, perspective correction and score fusion.

## Team

- Pasindu Bandara
- Ashen Imantha
- Chethani Thakshila
- Anutthara Subasinghe

## References

1. Kong, A. W. K. and Zhang, D. (2004). Competitive coding scheme for palmprint verification. *ICPR 2004*.
2. Zhang, D. et al. (2003). Online palmprint identification. *IEEE TPAMI*, 25(9).
3. Ojala, T. et al. (2002). Multiresolution gray-scale and rotation invariant texture classification with local binary patterns. *IEEE TPAMI*, 24(7).
4. Zuiderveld, K. (1994). Contrast limited adaptive histogram equalization. *Graphics Gems IV*.
5. Zhang, F. et al. (2020). MediaPipe Hands: On-device real-time hand tracking. arXiv:2006.10214.
