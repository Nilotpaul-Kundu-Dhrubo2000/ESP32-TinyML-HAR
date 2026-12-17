# ESP32 TinyML Human Activity Recognition

An embedded human activity recognition (HAR) project using the QMI8658 6-axis IMU and an ESP32-S3. The pipeline includes IMU data logging, Python-based model training and INT8 quantization, and on-device inference with TensorFlow Lite Micro.

> **Model status:** The model currently included in `firmware/har_inference/` is a synthetic-data placeholder for validating the firmware and deployment pipeline. It is not a model trained on the real recordings and its predictions should not be interpreted as meaningful HAR results. Collect real recordings and retrain before using it for activity recognition.

## Hardware

- Waveshare ESP32-S3-Touch-LCD-2.8 board
- QMI8658 accelerometer and gyroscope (6 channels)
- PCF85063 real-time clock

The display is not used by the current firmware.

## Pipeline

1. Log timestamped IMU data at 50 Hz using `firmware/imu_logger/`.
2. Download CSV recordings with `python/pull_data.py`.
3. Train and quantize the 1D CNN using `python/train.py`.
4. Export the INT8 model and generated configuration header.
5. Run inference on the ESP32-S3 using TensorFlow Lite Micro in `firmware/har_inference/`.

The model input is a 2-second window (100 samples) with six channels: ax, ay, az, gx, gy, gz. The target classes are standing, walking, and running.

## Repository layout

- `firmware/imu_logger/` — IMU data logger firmware
- `firmware/har_inference/` — ESP32-S3 inference firmware and model headers
- `python/` — data download, synthetic-data generation, training and quantization
- `tools/host_tflm_check/` — optional host-side TensorFlow Lite Micro check
- `docs/` — architecture and evaluation notes
- `data/raw/` — local recordings (not committed)
- `results/` — generated training outputs (not committed by default)

## Setup

Use Arduino IDE with the Espressif ESP32 core 3.x. Select **ESP32S3 Dev Module**, 16 MB flash, OPI PSRAM, and the 16 MB / 3 MB APP / 9.9 MB FATFS partition scheme. Enable USB CDC on boot.

For the inference firmware, install the Chirale TensorFlow Lite Micro Arduino library.

Install Python dependencies:

```bash
python -m venv .venv
# Activate the environment, then:
pip install -r python/requirements.txt
```

## Collect data and train

Flash `firmware/imu_logger/`, collect labelled recordings, and download them into `data/raw/`. Then run:

```bash
python python/train.py --data data/raw
```

For a pipeline smoke test with generated synthetic data:

```bash
python python/make_synthetic_data.py
python python/train.py --data data/synthetic
```

The training script exports the model and configuration headers used by the inference firmware. Review the generated report and confirm that the model was trained on real recordings before interpreting its metrics.

For a more conservative evaluation on unseen recording sessions, use the file-based split option supported by the training script:

```bash
python python/train.py --data data/raw --split file
```

Do not compare time-based and file-based split scores without clearly stating the evaluation protocol.

## Reported experiment

A supplied report screenshot records 97.1% INT8 test accuracy (232/239 windows) on a time-based split of 29 real recordings. These values have not been independently reproduced from the source archive because the associated real recordings and exported training artifacts were not included. The same recording sessions contributed windows to different time segments, so this result should not be described as session-independent generalization. See `docs/evaluation-notes.md` for details.

## Important notes

- Do not commit private or personally identifiable raw sensor recordings.
- The included synthetic placeholder model must be replaced by a model trained on real recordings before interpreting on-device predictions.
- Measure actual ESP32 inference latency, tensor-arena usage, and firmware memory on hardware; do not infer these from model size alone.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
