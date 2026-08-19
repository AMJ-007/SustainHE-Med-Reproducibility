# Cross-Platform Benchmark Results

This directory contains additional cross-platform reproducibility benchmarks for SustainHE-Med.

## RTX 5070 Windows 11 Benchmark

The `RTX5070_Windows11` directory contains benchmark results generated on a Windows 11 laptop equipped with an NVIDIA GeForce RTX 5070 Laptop GPU.

### Software Environment

- Operating System: Windows 11
- Python: 3.12.13
- PyTorch: 2.13.0+cu130
- CUDA available: Yes
- GPU: NVIDIA GeForce RTX 5070 Laptop GPU
- TenSEAL: 0.3.17
- scikit-learn: 1.9.0

### Result Files

- `heart_single_sample_runtime.csv` — runtime measurements for a single heart-disease inference sample.
- `heart_batch_scalability_results.csv` — CKKS runtime measurements across increasing batch sizes.

## Important Note

These results are supplementary cross-platform reproducibility benchmarks. They do not replace the original SustainHE-Med experimental results reported in the main repository.