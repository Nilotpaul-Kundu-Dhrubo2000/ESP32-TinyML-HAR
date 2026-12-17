# Model evaluation notes

The project owner supplied a training report for a run using 29 real recordings, 100-sample (2 s) windows, six IMU channels, and a 50 Hz sample rate. The report shows a time-based split and the following INT8 test results:

| Metric | Reported result |
|---|---:|
| Test windows | 239 |
| Correct predictions | 232 / 239 |
| Test accuracy | 97.1% |
| Standing recall | 100.0% (70 / 70) |
| Walking recall | 92.9% (92 / 99) |
| Running recall | 100.0% (70 / 70) |
| Float32 TFLite size | 23,256 bytes |
| Full-integer INT8 size | 11,160 bytes |
| INT8 / float prediction agreement | 100.0% |
| Parameters | 4,875 |
| MACs per inference | 201,696 |

The supplied confusion matrix shows seven walking windows classified as running.

## Interpretation and limitation

These are the values visible in the supplied report screenshot. They have not been independently reproduced from the ZIP because the corresponding real recordings, training outputs, and TFLite binaries were not included in that archive.

The report uses `split=time`: windows from different time segments of each recording are assigned to train, validation, and test. This avoids overlap between the segments, but the same recording session can contribute to all three sets. For a stronger estimate of generalization to new sessions, run the training script with `--split file`, which holds out entire recordings (the script requires at least three recordings per class). Report both protocols if comparing results.

The 97.1% figure should therefore be described as the result of the reported time-based test split, not as subject-independent or session-independent accuracy.
