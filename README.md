<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" alt="Syed Sarim Ahsan — AI Research Engineer &amp; Software Engineer" width="100%">
  </picture>
</div>

<p align="center">
  <a href="https://syedsarimahsan.netlify.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/portfolio-dark.svg"><img src="assets/icons/portfolio-light.svg" width="14" height="14" alt="" align="absmiddle"></picture>&nbsp;Portfolio</a> &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?user=rI6n0xoAAAAJ&hl=en"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/scholar-dark.svg"><img src="assets/icons/scholar-light.svg" width="14" height="14" alt="" align="absmiddle"></picture>&nbsp;Google Scholar</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/sarimahsan101"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/huggingface-dark.svg"><img src="assets/icons/huggingface-light.svg" width="14" height="14" alt="" align="absmiddle"></picture>&nbsp;Hugging Face</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/syed-sarim-ahsan-544198247/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/linkedin-dark.svg"><img src="assets/icons/linkedin-light.svg" width="14" height="14" alt="" align="absmiddle"></picture>&nbsp;LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://medium.com/@sarim.ahsan101"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/medium-dark.svg"><img src="assets/icons/medium-light.svg" width="14" height="14" alt="" align="absmiddle"></picture>&nbsp;Medium</a>
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/metrics-dark.svg">
    <img src="assets/metrics-light.svg" alt="15,000+ open-source downloads · 2 accepted papers · 15+ open-weight models · 2 PyPI packages" width="100%">
  </picture>
</div>

<br/>

AI Research Engineer and Computer Engineering undergraduate at **Sir Syed University of Engineering and Technology (SSUET)**, Karachi, currently serving as a **Data Science Intern** at **10Pearls Pakistan** and an **Application Support Engineer** at **Global Integration System (GIS)**.

My work centers on building and studying language model systems from first principles — spanning LLM inference optimization, custom **OpenAI Triton**, **CUDA C++**, **Vulkan/GLSL**, and **JAX/XLA** accelerator kernels, post-training alignment (**RLHF**, **DPO**, **GRPO**), knowledge distillation, and empirical mechanistic interpretability.

*Open to research engineering roles and academic collaborations in LLM systems, hardware acceleration, and post-training alignment. Complete project documentation, benchmarks, and CV are available at [syedsarimahsan.netlify.app](https://syedsarimahsan.netlify.app/).*

## Experience

| Role | Organization | Location | Period |
| :-- | :-- | :-- | :-- |
| **Data Science Intern** | [10Pearls Pakistan](https://www.linkedin.com/company/10pearls/) | Karachi, Pakistan | Nov 2026 – Present |
| **Application Support Engineer** *(prev. Software Engineer)* | [Global Integration System (GIS)](https://www.linkedin.com/company/globalintegrationsystem/) | London, UK (Remote) | Jan 2025 – Present |
| **AI Engineer Intern** | [TallyMarks Consulting (TMC)](https://www.linkedin.com/company/tallymarks-consulting?originalSubdomain=pk) | Karachi, Pakistan | Sep 2026 – Oct 2026 |
| **Machine Learning Engineer Intern** | [Evello Pathways](https://www.linkedin.com/company/elevvopaths/?originalSubdomain=eg) | Cairo, Egypt (Remote) | May 2026 – Jun 2026 |
| **IT Intern** | [IFFCO Pakistan](https://www.linkedin.com/company/iffco?originalSubdomain=pk) | Karachi, Pakistan | Sep 2025 – Oct 2026 |

## Research Interests

<table>
  <tr>
    <td width="50%" valign="top">
      <b>LLM Optimization &amp; Efficient Inference</b><br/>
      Paged attention, prefix caching, INT4/INT8 quantization, speculative decoding, KV-cache optimization, and high-throughput model serving.
    </td>
    <td width="50%" valign="top">
      <b>GPU &amp; Accelerator Kernel Engineering</b><br/>
      Custom OpenAI Triton, CUDA C++, Vulkan GLSL compute shaders, Cloud TPU (JAX/XLA), operator fusion, CUDA Graphs, and hardware profiling.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Post-Training &amp; Alignment</b><br/>
      RLHF, GRPO, DPO, PPO, reward modeling, parameter-efficient fine-tuning (LoRA/QLoRA), and hidden-state knowledge distillation.
    </td>
    <td width="50%" valign="top">
      <b>Mechanistic Interpretability</b><br/>
      Hidden-state linear probing, pre-generation hallucination detection, logit attribution, circuit discovery, and activation steering.
    </td>
  </tr>
</table>

## Selected Projects

| Project | Summary |
| :-- | :-- |
| **[Tensora](https://github.com/sarimahsan/tensora)**<br/><sub>PyPI: [`tensora-tpu`](https://pypi.org/project/tensora-tpu/) · [Docs](https://sarimahsan.github.io/tensora/documentation/)</sub> | Compile-once LoRA/QLoRA/DoRA/PiSSA fine-tuning engine in **JAX &amp; Flax NNX** for Google Cloud TPU (`v5e-1` / `v5e-8`) with native INT8 W8A8 MXU quantization, SmoothQuant, and verified Hugging Face PEFT export (**3,346.6 tok/s/chip** on Qwen2.5-7B; **7,557 tok/s** on 8-chip FSDP). |
| **[miniflash-triton](https://github.com/sarimahsan/miniflash-triton)**<br/><sub>OpenAI Triton · PyTorch</sub> | Paged, prefix-sharing LLM inference core featuring fused prefill attention, zero-copy paged GQA decode, INT8 KV cache, and CUDA-graph replay (**1.47×** batch-1 decode, **2.23×** batch-32 throughput, and **8.40×** lower shared-prefix TTFT on Llama-3.2-1B / L4). |
| **[vulkan-llm-decode](https://github.com/sarimahsan/vulkan-llm-decode)**<br/><sub>Pure C · 21 GLSL Shaders</sub> | Zero-framework quantized LLM decoding engine (`-nostdlib`) for unified-memory Intel UHD (Xe-LP) iGPUs, reaching **95.5%** of the GEMV DRAM roofline and **80.01 tok/s** GPU-only (**1.73×** vs. `llama.cpp` Vulkan). |
| **[Kernix](https://github.com/sarimahsan/Kernix)**<br/><sub>Open-Weight Models: [14B](https://huggingface.co/sarimahsan101/Kernix-14B) · [3B](https://huggingface.co/sarimahsan101/Kernix-3B)</sub> | Profiler-grounded GPU kernel optimization models trained on **490K+** NVIDIA Nsight Compute (`ncu`) executions across T4, L4, A100, and Blackwell, achieving **1.44×–1.85×** physical speedups with 100% JIT compilation parity. |
| **[InterpLens](https://github.com/sarimahsan/interplens)**<br/><sub>PyPI: [`interplens`](https://pypi.org/project/interplens/)</sub> | Interactive mechanistic interpretability workbench (`pip install interplens`) for zero-copy residual stream inspection, Direct Logit Attribution, Attribution Patching, and activation steering across 9 model families. |
| **[FastTransformer](https://github.com/sarimahsan/transformer-cuda)** · **[CUDA ML](https://github.com/sarimahsan/cuda-ml-from-scratch)**<br/><sub>CUDA C++ · Tensor Cores</sub> | Pure CUDA C++ deep learning primitives (2D tiled GEMM, online FlashSoftmax, Welford norm, fused 4-gate LSTM) and a hardware-aligned Transformer reaching **1.45×** speedup over `torch.compile`. |

## Publications

- S. S. Ahsan, "A Factorial Ablation Study of Activation Functions and Normalization Layers in Small-Scale Transformer Language Models," in *Proc. 2026 21st IEEE Int. Conf. Emerging Technologies (ICET)*, Pakistan, 2026.
- S. S. Ahsan, R. Siddiqui, and Rukaiya, "Cross-VM Domain Shift in HPC-Based Intrusion Detection," in *Proc. 2026 5th Int. Conf. Innovations in Computer Science (ICONICS'26)*, Karachi, Pakistan, 2026.

## Education & Recognition

- **B.S. in Computer Engineering** — Sir Syed University of Engineering and Technology (SSUET), Karachi *(2023 – 2027, Expected)* · 35% Merit Tuition Scholarship (three consecutive semesters).
- **University-Supported Conference Presentation** — Sir Syed University of Engineering and Technology *(2026)*.
- **Official Member** — [International Association of Engineers (IAENG)](https://www.iaeng.org/) *(2026 – Present)*.
- **3rd Place — "Build the Next Big Thing With AI" Hackathon** — DevMarketplace × SSUET Software Engineering Department *(2026)*.

## Technical Writing

- **[Tensor Processing Units: Architecture, Generations and Comparison with GPUs](https://syedsarimahsan.netlify.app/blogs/tpu_architecture.html)** — Systolic arrays, 3D torus pod scaling, optical circuit switching (OCS), and architectural comparison with modern GPUs.
- **[From Pascal to Ampere: What Three Generations of NVIDIA GPU Architecture Mean for CUDA Programmers](https://syedsarimahsan.netlify.app/blogs/pascal_to_ampere.html)** — SM microarchitecture evolution, shared memory ceilings, Tensor Core trajectories, and occupancy tuning.

*Additional essays on LLM internals, decoding, and systems engineering are published on [Medium](https://medium.com/@sarim.ahsan101) and [syedsarimahsan.netlify.app](https://syedsarimahsan.netlify.app/).*

## Technical Stack

| Domain | Technologies |
| :-- | :-- |
| **Languages** | Python · C++ · C · CUDA C++ · OpenAI Triton · GLSL · SQL · JavaScript / TypeScript · Bash |
| **ML & Research** | PyTorch · JAX / Flax NNX · Hugging Face (Transformers, TRL, PEFT) · TransformerLens · vLLM · LightGBM · Scikit-learn |
| **Hardware & Profiling** | CUDA · Vulkan Compute · Cloud TPU (XLA) · AMD ROCm · NVIDIA Nsight Compute (`ncu`) · CUDA Graphs |
| **Engineering & Infra** | FastAPI · Docker · AWS S3 · LangGraph · FAISS · Neo4j · PostgreSQL · Linux · Git / CI-CD |

<br/>

<div align="center">
  <sub>© 2026 Syed Sarim Ahsan · <a href="mailto:sarim.ahsan101@gmail.com">sarim.ahsan101@gmail.com</a> · <a href="https://syedsarimahsan.netlify.app/">syedsarimahsan.netlify.app</a> · <a href="https://orcid.org/0009-0003-2878-6754">ORCID</a></sub>
</div>
