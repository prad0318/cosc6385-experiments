# Comparing GPUs and TPUs on Google Colab

Report: [report/COSC6385_GPU_TPU_Report.pdf](report/COSC6385_GPU_TPU_Report.pdf)

## Contents

- `report/` - the report (PDF and HTML source) and its figures
- `results/merged_results_matmul.csv`, `merged_results_cnn.csv`, `merged_gemma_lora_results.csv` - merged results from both devices
- `results/results_*_T4.csv`, `results_*_TPU_v5e.csv` - the raw per-device CSVs as downloaded from Colab
- `results/gemma_samples_*.txt` - generated responses before and after LoRA fine-tuning, per device
- `notebooks/colab_gpu_tpu_benchmark_fixed.ipynb` - Parts 1 and 2 (starter notebook with the fixes described in the report)
- `notebooks/gemma_lora_tpu_vs_t4.ipynb` - Part 3 (Google's Gemma LoRA tutorial with timing and memory measurements added)

## Key results

| | T4 | TPU v5e-1 |
|---|---|---|
| Best matmul throughput | 4.45 TFLOPS (55% of fp32 peak) | 176.5 TFLOPS bf16 (90% of peak) |
| CNN images/s, batch 128 | 42.3k | 32.3k |
| CNN images/s, batch 512 (bf16) | 41.6k | 110.1k |
| Gemma 3 1B LoRA step time | 338.6 ms | 19.0 ms (17.8x faster) |

## Reproducing

Open each notebook in Colab, pick the runtime (T4 GPU or v5e-1 TPU), run all, and download the CSVs. The Gemma notebook needs a Kaggle API token in Colab Secrets (`KAGGLE_API_TOKEN`) and the Gemma 3 license accepted on kaggle.com/models/keras/gemma3. On a T4, use the High-RAM runtime.
