# Manan Arora

AI Engineer and ML researcher — MS in Electrical and Computer Engineering (Machine Learning & Signal Processing) at the University of Michigan. I've shipped production LLM systems used by millions of people at Honeywell and AuxoAI, and I currently research multimodal model fine-tuning at the Jason Corso Lab.

## Experience

**AI Engineering Intern, Honeywell Technologies** — May 2026 – Aug 2026 (4 mos)

**Researcher, Jason Corso Lab — University of Michigan** — Jan 2026 – present (9 mos)

**Research Assistant, Ziyou Song Lab — University of Michigan** — Oct 2025 – Jan 2026 (4 mos)

**Adaptive MAPPO** — multi-agent RL algorithm that dynamically balances centralized and decentralized value estimates. Evaluated across 72 experiments: a 21% late-training performance drop vs. 71% for the baseline. [Paper](https://github.com/Mack-26/RLProject/blob/main/EECS567_Phase2%20(2).pdf) · [Code](https://github.com/Mack-26/RLProject/tree/main/adaptive-mappo)

## Side projects

### [w4serve](https://github.com/Mack-26/w4serve) — LLM inference and serving
INT4 (W4A16) quantization for vLLM, built from the quantizer up: an AWQ quantizer, Triton GEMV/GEMM kernels with fused dequantization, a vLLM plugin that runs under CUDA graphs, and a cache-aware router over several vLLM replicas. On H100 with Qwen3-8B: perplexity 10.03 vs 10.19 for the official AWQ checkpoint, 1.41x faster batch-1 generation than bf16, and prefix-cache hit rate up from 51% to 69–77% with the router.

### [fused-training-kernels](https://github.com/Mack-26/fused-training-kernels) — GPU kernels for LLM training
Triton and CUDA C++ forward/backward kernels for RMSNorm, SwiGLU, RoPE and a fused linear + cross-entropy, benchmarked on H100 against eager PyTorch, `torch.compile` and Liger-Kernel. RMSNorm fwd+bwd is 1.42x faster than `torch.compile`; end to end, 1.37x the training throughput of eager with 46% less memory.

### [CaseGraph](https://github.com/Mack-26/casegraph) — AI investigation copilot
An investigation copilot for forensic accountants: a cited evidence graph you can question in plain English, running on self-hosted open-weight models.

### [RLProject](https://github.com/Mack-26/RLProject) — reinforcement learning
**Adaptive MAPPO**, a multi-agent RL algorithm with a learned blend of centralized and local critics (72 runs on PettingZoo/VMAS), and a reproduction of *Multistep Quasimetric Learning for Scalable Goal-Conditioned RL* (ICLR 2026), for ECE 567.

### [SO-101 arm](https://github.com/Mack-26/so101) — robot learning
A 6-DOF SO-101 arm with leader-follower teleoperation and an ACT imitation-learning policy trained with LeRobot: 50 demonstrations, 7/10 successful pick-and-place.

### [LearnPool](https://github.com/Mack-26/learnpool) — RAG product
AI classroom Q&A where answers come from the course's own materials with page-level citations. React + TypeScript, FastAPI, PostgreSQL/pgvector, deployed on Azure.

### [HRMS App](https://github.com/Mack-26/hrms-app) — mobile app
Flutter HR app for field staff (selfie attendance with location, leave, travel, expenses), shipped to iOS and Android; Clean Architecture, offline-first.

## Education
- **University of Michigan — Ann Arbor** — MS, Electrical and Computer Engineering (Machine Learning & Signal Processing), Aug 2025 – May 2027
- **Sardar Patel Institute of Technology** — B.Tech, Electronics and Telecommunication Engineering, GPA 3.96/4.0, Aug 2019 – Jun 2023

## Tools & tech
<img src="https://skillicons.dev/icons?i=py,java,cpp,js,ts,react,gcp,azure,docker,kubernetes,linux,postgres,mongodb,pytorch,tensorflow,opencv,git" alt="Skill icons" />

ML/AI: Reinforcement Learning · Hugging Face · vLLM · OpenAI SDK · LangGraph · RAG · Vision-Language Models · Inference-Time Optimization · Knowledge Graphs (RDF/OWL)

## GitHub stats
<p align="left">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Mack-26&show_icons=true&theme=default&hide_border=true&count_private=true" alt="Manan's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mack-26&layout=compact&theme=default&hide_border=true" alt="Top languages" />
</p>
<img src="https://streak-stats.demolab.com/?user=Mack-26&theme=default&hide_border=true" alt="GitHub streak stats" />

## Contact
aromanan@umich.edu · [LinkedIn](https://www.linkedin.com/in/mananarora2611/)

Open to opportunities — [resume](https://drive.google.com/file/d/1wQ-PCU5ob8x-5H9jFWtKGHQoEf3ytWd_/view?usp=drive_link) available on request or via LinkedIn above.
