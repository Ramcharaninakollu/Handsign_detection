# Hand Gesture Recognition

A Python-based hand gesture recognition project using MediaPipe, OpenCV and TensorFlow Lite.

## Project provenance

This repository is an adaptation of the open-source project [hand-gesture-recognition-mediapipe](https://github.com/kinivi/hand-gesture-recognition-mediapipe) by **Nikita Kiselov (kinivi)**. That repository identifies itself as an English translation of [hand-gesture-recognition-using-mediapipe](https://github.com/Kazuhito00/hand-gesture-recognition-using-mediapipe) by **Kazuhito Takahashi**.

The upstream project provides the core hand-landmark detection, gesture-classification workflow, model structure and training notebooks. This repository contains local educational changes and should not be represented as an independently authored implementation of that underlying work.

## Requirements

The original project uses MediaPipe, OpenCV and TensorFlow. Dependency versions may need adjustment for your Python version and operating system.

## Run

From the repository root, install compatible dependencies and run:

```bash
python app.py
```

The application uses the default webcam. Press Esc to exit.

## Upstream references and credits

- [kinivi/hand-gesture-recognition-mediapipe](https://github.com/kinivi/hand-gesture-recognition-mediapipe) — English translation and improvements.
- [Kazuhito00/hand-gesture-recognition-using-mediapipe](https://github.com/Kazuhito00/hand-gesture-recognition-using-mediapipe) — original project author.
- [MediaPipe](https://mediapipe.dev/) — hand landmark detection.
- [OpenCV](https://opencv.org/) — image capture and processing.
- [TensorFlow](https://www.tensorflow.org/) — model tooling.

## License

The upstream-derived portions are distributed under the Apache License, Version 2.0. See [LICENSE](LICENSE). Preserve the upstream attribution and licence when redistributing. Third-party dependencies and model assets may have their own terms; check those terms separately.

This repository is an educational adaptation. Please consult the upstream repositories for the canonical implementation and its history.
