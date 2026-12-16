# BindleBot Local AI Workstation: Hardware Benchmarks & Thermal Logs

Reproducible local inference benchmarks, power draw, and acoustic measurements for the BindleBot Personal AI Computer (PAC).

## Hardware Configuration Tested

* **GPU (Standard 16 GB PAC):** NVIDIA Tesla V100 SXM2 (16 GB HBM2, 900 GB/s memory bandwidth, 5,120 CUDA cores, 640 Tensor Cores) with custom quiet active air cooling
* **GPU (Optional 32 GB PAC):** NVIDIA Tesla V100 SXM2 (32 GB HBM2, 900 GB/s) for 100% in-VRAM 24B-32B dense models and local LoRA/QLoRA fine-tuning (125 TFLOPS Tensor Cores)
* **CPU & Display:** AMD Ryzen 7 5700G (8 Cores / 16 Threads; Radeon Vega 8 iGPU handles desktop display output so 100% of HBM2 VRAM remains dedicated to AI compute)
* **System RAM:** 32 GB DDR4 Dual Channel (user-upgradeable up to 64 GB)
* **Storage:** 1 TB PCIe 4.0 x4 NVMe SSD (user-upgradeable)
* **Chassis & Power:** Compact Mini-ITX form factor, 650W 80+ Gold PSU, ~40 W idle wall draw / 300 W max system TDP, <35 dB(A) idle acoustics
* **Operating System:** Ubuntu 24.04 LTS Desktop (air-gapped capable, zero telemetry) with NVIDIA R580 LTS / CUDA 12.x, `ollama.service` (`:11434`), Open WebUI, `faster-whisper` (`distil-large-v3`), ComfyUI (`:8188`), and `/opt/finetune` (PyTorch, PEFT, TRL, `bitsandbytes`)

## Verified Local Inference Benchmarks (Q4_K_M, Air-Gapped)

| Model | License | Quantization | Context | VRAM Used | Prompt Eval | Generation Speed |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gemma 4 12B** | Open-Weight | Q4_K_M | 8K | 8.5 GB / 16 GB | 275.3 tokens/s | 111.9 tokens/s |
| **Ai2 OLMo 2 13B** | Apache 2.0 | Q4_K_M | 8K | 8.9 GB / 16 GB | 567.5 tokens/s | 74.8 tokens/s |

* **First-Token Latency:** <75 ms average

## Thermal, Power & Acoustic Notes

* **Idle Power & Acoustics:** System draws ~40 W at idle and stays under 35 dB(A) with the V100 SXM2 cooled by a custom active air shroud.
* **Logged `nvidia-smi` Thermal & Power Profile (67-Sample Continuous `gemma4:12b` Run, `logs/thermal_log.csv`):**
  * **GPU Idle Baseline:** 24.17 W - 24.65 W board draw at 36 C (`0%` GPU utilization)
  * **Sustained Inference Load (93-94% GPU utilization):** 155.2 W - 160.4 W sustained GPU board draw (294.66 W peak burst during prompt evaluation)
  * **Thermal Ceiling & Cooldown:** Peaks at 81 C during prompt evaluation and stabilizes at 78 C under continuous generation with zero throttling, dropping to 69 C within 30 seconds of cooldown
* **Air-Gapped Verification:** All runs above were executed with the Ethernet cable unplugged to verify 100% local execution.

## Reproduce Locally on Your PAC

* **Check GPU & Thermals:** `nvidia-smi --query-gpu=name,memory.total,temperature.gpu,power.draw --format=csv`
* **Run Gemma 4 12B:** `ollama run gemma4:12b --verbose "Explain why 900 GB/s HBM2 memory bandwidth speeds up local LLM token generation."`
* **Run Ai2 OLMo 2 13B:** `ollama run olmo2:13b --verbose "Explain why 900 GB/s HBM2 memory bandwidth speeds up local LLM token generation."`
* **Verify CPU & RAM:** `lscpu | grep "Model name" && free -h`
