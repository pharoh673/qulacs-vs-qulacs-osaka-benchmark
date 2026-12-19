# Qulacs and Qulacs-Osaka training times on two moons

[Open the benchmark notebook](Qulacs%20vs%20qulacs-osaka%20benchmark.ipynb)

How much does the simulator implementation affect training time for a variational classifier? The notebook compares elapsed time and classification accuracy across several circuit configurations on the two-moons dataset.

The saved outputs report speedup factors from **1.62× to 2.18×** for Qulacs-Osaka. These ratios describe individual runs on the benchmark machine. They depend on the circuit, training workload and runtime environment. Compare the accuracy curves alongside the timings.

## Benchmark Results

### Extended Training: Qulacs vs Qulacs-Osaka (1000 Epochs, 4Q 3L)
![Extended Training: Qulacs vs Qulacs-Osaka (1000 Epochs, 4Q 3L)](extended-training.jpg)

This plot shows the extended training performance over **1000 epochs** for both Qulacs and Qulacs-Osaka with 4 qubits and 3 layers.

### Qulacs vs Qulacs-Osaka: Performance Benchmark
![Qulacs vs Qulacs-Osaka: Performance Benchmark](performance-benchmark.jpg)

This figure compares the **performance** (speed and accuracy) of **Qulacs** and **Qulacs-Osaka** during training.

### Training Curves: Qulacs vs Qulacs-Osaka Across Architectures
![Training Curves: Qulacs vs Qulacs-Osaka Across Architectures](training-curves.jpg)

This shows the **training curves** for both frameworks, illustrating accuracy over time across different network architectures.

---
## Experiment Setup

### Model Architecture
The model consists of:
1. **Feature Map**: Encodes classical data into a quantum state using **RY** and **RZ** gates.
2. **Variational Layer**: Contains **RX**, **RY**, **RZ** gates for parameter optimization and **CNOT** gates for entanglement.

### Training
- **Optimizer**: Adam optimizer
- **Gradient Calculation**: Parameter shift rule for gradient calculation
- **Epochs**: The model is trained for **50 epochs** initially, and then extended to **1000 epochs** for benchmarking.

### Dataset
- The **Moons dataset** is used for binary classification tasks, where the data is split into training and testing sets.
- Features are normalized using **StandardScaler** from **scikit-learn**.

---
