# Seong Ho Jeon (전성호)

B.S. Electronic Engineering, Kyung Hee University (2021 ~)
Undergraduate Researcher at WIN Lab

**Research Interests:** AI Systems · Efficient LLM Inference · AI Accelerators · Reinforcement Learning

---

## 🎓 Experience

- **WIN Lab, Kyung Hee University** | Undergraduate Researcher | March 2025 – Present
- **LG Aimers 8th Cohort** | LLM Quantization · **Top 7% (39/628 teams)** | Jan 2026 - Feb 2026
- **SK mySUNI SUNNY C 4th Cohort** | LLM-based Software Test Automation | June 2025 - Sep 2025
- **2026 KNU IDEC Creative Circuit Design Challenge** | Digital System Design | July 2026 - Nov 2026
  
---

## 🏆 Awards

- **Bronze Award (IDEC Center Director's Award)** | 2026 KNU IDEC Creative Circuit Design Challenge | Nov 2026
- **Encouragement Award** | 2026 AI Smart Campus Challenge | Nov 2026

---

## 📄 Research Papers

- **Battery-Aware Two-Timescale Optimization for UAV-Assisted Video Delivery in Vehicular Networks**  
  *First Author · Under Review, IEEE ICC 2027*

---

## 🔬 Selected Projects

**[Cross-Model KV Cache Reuse and Compression for Device-Edge LLM Serving with LoRA](https://github.com/pancake-ho/KV-cache)**  
*Capstone Design (Undergraduate Thesis), 2026*

- Built LoRA-based cross-model KV mapping, semantic cache reuse, 5-bit Triton bitpacking, and a device-edge serving pipeline.
- Reduced mean TTFT by **22.0%** while improving QA F1 by **9.1 points** over linear mapping.
- Increased cache hits from **30/192 to 192/192** under a 4 GiB cache budget compared with BF16 KV.

**[PULSE: PPO-Guided Winograd CNN Accelerator](https://github.com/pancake-ho/idec-2026)**  
*2026 KNU IDEC Creative Circuit Design Challenge — Bronze Award*

- Applied PPO to hardware design space exploration for MNIST inference and DASH video quality classification.
- Achieved **59.4% smaller cell area** and **37.2% fewer inference cycles** with **99.0% accuracy** on the competition MNIST test set.

**[EXAONE 4.0 1.2B Quantization & Serving Optimization](https://github.com/pancake-ho/Aimers_8th)**  
*LG Aimers 8th Cohort — Top 7%*

- Conducted W8A8 quantization (vLLM, llm-compressor), multi-domain calibration dataset construction, and AutoRound / LoRA / QLoRA ablations.

**DRAM-Based BNN Inference Accelerator**  
*IDEC MyChip MPW Submission, 2026*

- Designed controller and DRAM custom layouts and completed DRC/LVS verification for MPW submission.

**[PPO-Based Low-Latency Live Streaming](https://github.com/pancake-ho/AISmartCampus-2026)**  
*SmartAICampus 2026 — Encouragement Award (Team WINLiveSync)*

- Built a browser-based DASH testbed to validate joint PPO control of bitrate, playback speed, and chunk skipping under emulated wireless conditions.
- At **40 dB SNR**, vs. dash.js ABR, increased average bitrate from **2.438 to 3.607 Mbps**, reduced live latency from **7.16 to 6.63 s**, and cut cumulative stall time from **4.2 to 1.3 s**.

---

## 🛠️ Tech Stack

- **Languages:** Python, C/C++, Verilog, SystemVerilog
- **AI & GPU:** PyTorch, CUDA, Triton, vLLM
- **Hardware & EDA:** Cadence, Vivado, OpenROAD
- **Environment:** Linux, Slurm, Docker, Git
