Deep Ensemble Anomaly Detection in GNSS Time-Series

Overview

Global Navigation Satellite Systems (GNSS) play a critical role in positioning, navigation, geodesy, tectonic monitoring, and hazard early-warning systems. However, GNSS observations are frequently affected by anomalies such as multipath effects, receiver outages, cycle slips, equipment failures, ionospheric disturbances, and signal interference.

This project presents a Deep Ensemble Anomaly Detection Framework that combines LSTM Autoencoders, Isolation Forest, One-Class Support Vector Machine (OC-SVM), and Ensemble Voting to accurately identify anomalies in GNSS time-series data. The framework is designed for both retrospective quality control and real-time monitoring applications.

---

Problem Statement

Traditional GNSS anomaly detection methods rely heavily on statistical thresholds and rule-based approaches, which often struggle with:

- Non-stationary GNSS error characteristics
- Complex temporal dependencies
- Large-scale monitoring systems
- High false-positive rates
- Poor adaptability to unseen anomaly patterns

The goal of this project is to develop a robust machine learning-based framework capable of detecting anomalous behavior across diverse GNSS stations while maintaining high accuracy and low inference latency.

---

Dataset

The study utilizes daily GNSS coordinate time-series data collected from 10 Nevada Geodetic Laboratory (NGL14) stations:

- AB07
- CAGL
- DAEJ
- GLDR
- OUSD
- P224
- RABT
- STJO
- WELS
- ZIMM

These stations represent diverse geographic and operational environments, providing a realistic benchmark for anomaly detection.

---

Methodology

Data Preprocessing

The preprocessing pipeline includes:

- Quality filtering using coordinate uncertainty thresholds
- STL decomposition for trend and seasonal separation
- Daily resampling
- Min-Max normalization
- Sliding window sequence generation

Feature Engineering

A comprehensive 15-feature representation was created using:

- North, East, and Up displacement residuals
- First-order differences
- Hilbert transform amplitude and phase
- Satellite count statistics
- Coordinate uncertainty metrics
- Signal quality indicators
- Environmental metadata (when available)

Deep Learning Architecture

LSTM Autoencoder

The LSTM Autoencoder serves as the primary temporal anomaly detector:

Encoder

- LSTM (128 units)

Latent Representation

- Compressed sequence embedding

Decoder

- LSTM (128 units)

Regularization

- Dropout (0.2)

The model learns normal GNSS behavior and identifies anomalies through reconstruction error analysis.

Additional Detection Models

To improve robustness, two unsupervised anomaly detection algorithms were integrated:

- Isolation Forest
- One-Class Support Vector Machine (OC-SVM)

A Moving Average detector was also included as a statistical baseline.

Ensemble Voting Strategy

An observation is classified as anomalous when it is flagged by at least two out of four detectors, improving reliability while reducing false positives.

---

Model Optimization

Several hyperparameters were evaluated:

Hyperparameter| Tested Values| Final Value
LSTM Units| 32, 64, 128| 128
Sequence Length| 15, 30, 60| 30
Dropout Rate| 0, 0.2, 0.4| 0.2
Isolation Forest Estimators| 100, 200, 500| 200
Moving Average Window| 5, 7, 14| 7

A detailed sequence-length analysis demonstrated that 30-day windows provided the optimal balance between temporal context and anomaly sensitivity.

---

Key Innovations

Non-Parametric Thresholding

Instead of traditional Gaussian assumptions, anomaly thresholds were determined using the 99th percentile of reconstruction error, resulting in:

- Improved detection accuracy
- Reduced false positives
- Better robustness to non-Gaussian residual distributions

Hybrid Deep Ensemble Framework

The project combines:

- Temporal learning capability of LSTM Autoencoders
- Distribution-based detection from Isolation Forest
- Boundary-based anomaly detection using OC-SVM
- Consensus-driven ensemble voting

This hybrid strategy leverages the strengths of multiple approaches while minimizing individual weaknesses.

---

Results

Overall Performance

Detector| Precision| Recall| F1-Score
LSTM Autoencoder| 0.979| 1.000| 0.989
Isolation Forest| 0.979| 0.997| 0.988
One-Class SVM| 0.985| 0.968| 0.977
Moving Average| 0.982| 0.078| 0.139

Key Achievements

- Achieved 0.989 ± 0.005 Mean F1-Score
- Reduced false positives by 18%
- Achieved >98% detector agreement on major anomalies
- Successfully detected:
  - Coseismic events
  - Receiver outages
  - Multipath disturbances
  - Equipment failures

Real-Time Readiness

Metric| Value
Batch Processing (8000 samples)| 0.41 sec
Average Detection Latency| < 7 sec
Training Time per Station| < 15 min

These results demonstrate the framework's suitability for operational GNSS monitoring systems.

---

Tech Stack

- Python
- TensorFlow / Keras
- Scikit-learn
- NumPy
- Pandas
- SciPy
- Matplotlib
- NVIDIA RTX-A4500 GPU

---

Applications

- GNSS Network Health Monitoring
- Geodetic Quality Control
- Earthquake and Hazard Early-Warning Systems
- Infrastructure Monitoring
- Satellite Navigation Reliability Assessment
- Real-Time Geospatial Analytics

---

Future Work

Potential improvements include:

- Multi-GNSS integration (GPS, Galileo, BeiDou, GLONASS)
- Graph Neural Networks for spatial station relationships
- Explainable AI for anomaly interpretation
- Advanced thresholding using Extreme Value Theory
- Cloud-based deployment for large-scale monitoring

---

Conclusion

This project demonstrates the effectiveness of combining deep learning and ensemble machine learning techniques for GNSS anomaly detection. By integrating LSTM Autoencoders with Isolation Forest and OC-SVM models, the framework achieves state-of-the-art detection performance while maintaining operational efficiency and real-time applicability. The proposed approach provides a scalable solution for ensuring the reliability and integrity of high-precision GNSS systems.
