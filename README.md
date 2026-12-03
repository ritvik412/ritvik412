### Hi, I'm Ritvik 👋

I'm an ML/MLOps engineer at **mlhealth360**, where I train medical-imaging models and run them in production on Azure Databricks. Outside work, I build reinforcement-learning environments and the verifiers that grade them. My work sits where ML research meets production engineering, from vision pipelines to RL post-training

🌐 **Portfolio:** [ritvik412.github.io](https://ritvik412.github.io) · 🤗 [Hugging Face](https://huggingface.co/ritvik360) · 💼 [LinkedIn](https://www.linkedin.com/in/ritvik-shrivastava-2b98a2258) · ✉️ ritvikshriv2004@gmail.com

---

#### 🏆 Highlights

- 🥇 **1st place**, AMD AI Reinforcement Learning Hackathon, IIT Delhi 2026 (500+ Participants): trained Llama-3.1-8B to play Minesweeper with SFT + GRPO ([repo](https://github.com/kamalenoch/IITD_Feb26_RL_MINESWEEPER))
- 🤝 **Open-source contribution** to Hugging Face OpenEnv ([PR #1034](https://github.com/huggingface/OpenEnv/pull/1034))

#### 🧪 Projects

| Project | What it is |
|---|---|
| [**NL2SQL-Bench**](https://github.com/ritvik412/nl2sql_hackathon) | OpenEnv gym for multi-step SQL agents, with a deterministic reward. I used it to train Qwen2.5-Coder-7B with GRPO ([Space](https://huggingface.co/spaces/ritvik360/nl2sql-bench), [model](https://huggingface.co/ritvik360/qwen-7b-nl2sql-merged_1)) |
| [**PhysTax**](https://github.com/ritvik412/phystax) | Measures what an AI scientist loses when it can only see experiments through video tracking. Hidden physics laws, predictions sealed before testing, numeric grading |
| [**GharScan**](https://github.com/ritvik412/gharscan) | Offline building-defect inspector: Qwen2-VL-2B with LoRA, CLIP deduplication of the training data, 941 MB GGUF ([write-up](https://huggingface.co/blog/build-small-hackathon/gharscan-article)) |

---

#### 🔬 Research areas

**🎯 Reinforcement learning for LLMs**
- **RLVR:** execution-based, deterministic verifiers, partial-credit reward shaping, no LLM judges
- **Policy optimization:** GRPO and Dr. GRPO, group-relative advantages, KL control, SFT → GRPO pipelines
- **Environment design:** OpenEnv `reset`/`step`/`state`, multi-turn episodes, sandboxed execution, oracle-generated curricula
- **Reward integrity:** reward-hacking audits, verifier mutation testing, hidden fixtures, commit-before-test protocols

**👁️ Computer vision**
- 2D and 3D CNN classifiers and ensembles, probability calibration (ECE), recall vs specificity trade-offs
- Object detection (bounding boxes), semantic segmentation, quantitative measurement from masks
- Video tracking (SAM), optical flow, perspective transforms
- Dataset engineering: CLIP-embedding deduplication, leakage control, study-level evaluation

**🧠 NLP and LLMs**
- Text-to-SQL agents, structured JSON action spaces, prefix-forced and constrained outputs
- Synthetic data generation: execution-validated templates, LLM paraphrasing, anti-memorization value swapping
- PEFT/LoRA fine-tuning, adapter merging, GGUF quantization, vLLM serving
- Hallucination auditing with rule-based verifiers, and the limits of ROUGE-L and BERTScore

**🩻 Vision-language and medical AI**
- VLMs for visual question answering and grounded report generation
- Medical LLMs/VLMs constrained to findings from upstream models, so every claim can be checked
- Medical-imaging pipelines: classification, detection, segmentation and report drafting in production

#### 🛠️ Tech stack

**ML and LLMs**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![TRL](https://img.shields.io/badge/TRL_(GRPO,_SFT)-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![PEFT](https://img.shields.io/badge/PEFT_/_LoRA-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Unsloth](https://img.shields.io/badge/Unsloth-000000?style=flat-square)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**MLOps and cloud**
![Azure Databricks](https://img.shields.io/badge/Azure_Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Azure Blob Storage](https://img.shields.io/badge/Azure_Blob_Storage-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![HF Spaces](https://img.shields.io/badge/HF_Spaces-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Data and languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
