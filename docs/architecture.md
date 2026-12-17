# System architecture

## Hardware

The project targets the Waveshare ESP32-S3-Touch-LCD-2.8 board (V1/V2) and uses its QMI8658 six-axis IMU (3-axis accelerometer + 3-axis gyroscope) and PCF85063 RTC. The display is not initialized by either sketch.

## Data acquisition

`firmware/imu_logger/` samples the IMU at 50 Hz, buffers samples, labels recordings as standing/walking/running, and stores CSV files in the board filesystem. The RTC provides recording timestamps. `python/pull_data.py` communicates with the logger through USB serial and downloads CSV recordings to `data/raw/`.

Each row contains:

`t_ms, ax_g, ay_g, az_g, gx_dps, gy_dps, gz_dps`

## Training and export

`python/train.py` resamples recordings to a 50 Hz grid, trims recording boundaries, creates 100-sample (2 s) windows, augments training windows, trains a compact CNN, converts it to TFLite variants, evaluates them, and exports the full-integer INT8 model as C headers for the inference sketch.

## Embedded inference

`firmware/har_inference/` maintains a rolling 100 x 6 sample window, applies the training-set normalization and input quantization parameters, invokes TensorFlow Lite Micro, smooths recent predictions, and logs activity transitions. The model runs every 25 new samples (0.5 s hop) at a 50 Hz sample rate.

## Important model provenance note

The `model_config.h` included in the supplied archive identifies its embedded model as a **synthetic-data placeholder**. It is useful for checking the build and inference pipeline, but its predictions must not be interpreted as real activity recognition. Run training on your own validated recordings before using the firmware for real measurements. The reported 97.1% result from the separate 29-recording experiment is documented as a reported result, not as a result reproduced from the model files currently included in this archive.
