BindleBot Local AI Workstation — Hardware Benchmarks & Thermal Logs

Reproducible local inference benchmarks, power draw, and acoustic measurements for the BindleBot Personal AI Compute Workstation.

Hardware Configuration Tested

• GPU (Standard 16 GB Edition): NVIDIA Tesla V100 SXM2 (16 GB HBM2, 900 GB/s memory bandwidth, 5,120 CUDA cores, 640 Tensor Cores) with custom quiet active air cooling
• GPU (Optional 32 GB Edition): NVIDIA Tesla V100 SXM2 (32 GB HBM2, 900 GB/s) for 100% in-VRAM 24B–32B dense models and local LoRA/QLoRA fine-tuning (125 TFLOPS Tensor Cores)
• CPU & Display: AMD Ryzen 7 5700G (8 Cores / 16 Threads; Radeon Vega 8 iGPU handles desktop display output so 100% of HBM2 VRAM remains dedicated to AI compute)
• System RAM: 32 GB DDR4 Dual Channel (user-upgradeable)
• Storage: 1 TB WD_BLACK SN7100 PCIe 4.0 x4 NVMe SSD (user-upgradeable)
• Chassis & Power: Compact Mini-ITX form factor, 650W 80+ Gold PSU, 300W system TDP, <35 dB(A) idle acoustics
• Operating System: Ubuntu LTS (air-gapped capable, zero telemetry) with NVIDIA CUDA Toolkit, Ollama, and Open WebUI

Verified Local Inference Benchmarks (Q4_K_M, Air-Gapped)


Model	Quantization	Context	VRAM Used	Prompt Eval	Generation Speed
Qwen 3.5
	Q4_K_M	32K	8.9 GB / 16 GB	187.8 tokens/s	97.3 tokens/s
Gemma 3 12B
	Q4_K_M	8K	9.5 GB / 16 GB	138.1 tokens/s	95.0 tokens/s

• First-Token Latency: <75 ms average

Thermal, Power & Acoustic Notes

• Idle Acoustics: System idles under 35 dB(A) with the V100 SXM2 cooled by a custom active air shroud.
• Sustained Load: Under continuous token generation, total wall draw remains within the 300W TDP envelope with stable GPU core/HBM2 temperatures and zero thermal throttling.
• Air-Gapped Verification: All runs above were executed with the Ethernet cable unplugged to verify 100% local execution.

Reproduce Locally on Your Unit

• Check GPU & Thermals: nvidia-smi --query-gpu=name,memory.total,temperature.gpu,power.draw --format=csv
• Run Timed Generation: ollama run gemma3:12b --verbose "Explain CUDA memory bandwidth"
• Verify CPU & RAM: lscpu | grep "Model name" && free -h

Late-2026 Price-to-Bandwidth Context

• BindleBot 16 GB ($1,999): 900 GB/s dedicated HBM2 + native CUDA + 1-year hardware warranty.
• BindleBot 32 GB ($2,999): 32 GB dedicated HBM2 (900 GB/s) + 125 TFLOPS Tensor Cores for local LoRA/QLoRA fine-tuning.
• Comparable Market Alternatives: Entry Apple Mac Studio M5 Max starts at $2,499+ (460 GB/s unified memory, no CUDA); 64 GB / 1 TB M5 Max is $3,799; Arx Box 64 GB is $3,495 (~256 GB/s, no CUDA); NVIDIA DGX Spark lists at $6,950 MSRP (273 GB/s LPDDR5x).
