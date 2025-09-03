# Accelerated Anomaly Detection in Computer Networks\

This project implements a high-performance anomaly detection system for network traffic using a hybrid machine learning model. It leverages Intel's oneAPI libraries to significantly accelerate model training performance on standard hardware.
The system processes .pcap files captured from Wireshark to identify unusual patterns indicative of network failures or security threats.

## Tech Stack
Data Capture: Wireshark
Core Libraries: Python, Pandas, NumPy
Machine Learning: TensorFlow, Scikit-learn
Performance Acceleration: Intel Extension for TensorFlow, Intel Extension for Scikit-learn

## How It Works
1. **Data Processing**
The system ingests network traffic data captured by Wireshark, using features like Time, Source/Destination IP, Protocol, and Packet Length for analysis.
2. **Hybrid Anomaly Detection Model**
A dual-model approach ensures robust and accurate threat detection:
Autoencoder (TensorFlow): A deep learning model is trained to learn the pattern of "normal" network behavior. It flags anomalies by identifying data points that it cannot reconstruct accurately (i.e., those with a high Mean Squared Error).
Isolation Forest (Scikit-learn): This ensemble model isolates anomalies by finding data points that are "easier" to separate from the rest of the data.
Anomalies are confirmed if they are flagged by both models, increasing the system's precision.


## Key Results: Performance Acceleration
By integrating Intel's oneAPI optimizations, model training performance was drastically improved with minimal code changes.
**Without Intel Extensions**: Average epoch training time was **~560ms**
**With Intel Extensions**: Average epoch training time was reduced to **~240ms**
This represents a >2x performance increase, demonstrating the power of hardware-specific optimizations for machine learning workloads.

## Example Anomalies Detected
The system successfully identified real-world network issues, including:
Destination Unreachable (Port unreachable) errors
Malicious Encrypted Data streams
Suspicious DNS queries (_nfs._tcp.local)

## How to Enable Intel Optimizations
### Scikit-learn
Add the following two lines to your Python script:

### Python
```python
from sklearnex import patch_sklearn
patch_sklearn()
```

### TensorFlow
Enable oneDNN optimizations by setting the following environment variable before running your script:
```bash
export TF_ENABLE_ONEDNN_OPTS=1
```