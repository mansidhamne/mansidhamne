## Hi, I'm Mansi Dhamne 👋

M.S. student in Computer Science @ UC San Diego. Previously B.Tech @ SPIT Mumbai, research @ Purdue and IIT Bombay.  
I work on **ML systems and reliable AI**: making LLM serving fast and agents robust, and finding out why models break when real-world inputs get messy.

<a href="https://mansidhamne.github.io"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-24292F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEwIi8%2BPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz48cGF0aCBkPSJNMiAxMmgyMCIvPjwvc3ZnPg%3D%3D" height="28"></a>
<a href="https://scholar.google.com/citations?user=NK5887wAAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" height="28"></a>
<a href="https://www.linkedin.com/in/mansi-dhamne/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDEgMSAwLTQuMTI1IDIuMDYyIDIuMDYyIDAgMCAxIDAgNC4xMjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" height="28"></a>
<a href="mailto:mdhamne@ucsd.edu"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" height="28"></a>

### 🔭 What I'm working on

- **LLM inference serving.** KV-cache-aware routing and scheduling for multi-turn vision-language chat, and tracing where the latency tail really comes from ([KVSim](https://github.com/mansidhamne/kvsim)).
- **Fault-tolerant agents.** Recovering multi-agent LLM teams from a fault without restarting everything, and agents that ask instead of guessing when a request is ambiguous ([Restart ≠ Recovery](https://github.com/mansidhamne/agent-state-recovery), [AmbiSense](https://github.com/mansidhamne/ambi-sense)).
- **Robust multimodal ML for health and speech.** Clinical speech recognition, safety-gated medical RAG, and diagnosing silent failures in medical VQA models (Purdue, ICML 2026 SD4H).

> 📫 Open to **Summer 2027 internships** in ML systems, ML engineering and applied AI research.

### ⚡ KVSim

<a href="https://github.com/mansidhamne/kvsim"><img alt="GitHub stars" src="https://img.shields.io/github/stars/mansidhamne/kvsim?style=for-the-badge&logo=github&label=Star" height="28"></a>

[**KVSim**](https://github.com/mansidhamne/kvsim) is a KV-cache-aware router and step-level simulator for multi-turn VLM serving on vLLM, built and measured on two Tesla T4s. Cache-aware routing cuts TTFT p99 by **38%** against round-robin on VisionArena, and gets 40% more cache hits than session affinity on the Mooncake trace. The simulator traced the decode-latency tail to the unchunked vision encoder: moving the encoder to its own GPU cut decode stalls by **73%**.

### 🛟 Trace, Repair, Replay: Selective Recovery in Agentic Crews

<a href="https://github.com/mansidhamne/agent-state-recovery"><img alt="GitHub stars" src="https://img.shields.io/github/stars/mansidhamne/agent-state-recovery?style=for-the-badge&logo=github&label=Star" height="28"></a>

[**agent-state-recovery**](https://github.com/mansidhamne/agent-state-recovery) is selective fault recovery for LLM agent teams that share a common board. It records which agent read what, traces a fault, repairs the board and files, and reruns only the agents the fault reached. Over 6,013 live recoveries, restarting on the kept state was correct 86% of the time; selective recovery was correct **98.6%** of the time and used **31% fewer model calls** than a full reset.

### 📄 Selected publications

- **Predicting Prosodic Boundaries for Children's Texts.** EMNLP 2025 (Main, Oral). Now part of IIT Bombay's TARA reading platform, used across 1,200+ schools.
- **Interpretable Text-Based Prosodic Boundary Prediction for Hindi Children's Stories.** MRL Workshop @ EMNLP 2026.
- **[Beyond Accuracy: Robustness Analysis of Encoders and Fusion in Medical VQA](https://openreview.net/pdf?id=g9PRvysBkU).** SD4H @ ICML 2026.
- **Robust and Interpretable Multimodal Fusion in Med-VQA.** SECURE-AI4H @ AAAI 2026.

The full list is on [Google Scholar](https://scholar.google.com/citations?user=NK5887wAAAAJ). Code for the prosody work is in [English](https://github.com/mansidhamne/Prosodic-Boundary-Prediction-Children-Dataset) and [Hindi](https://github.com/mansidhamne/hinid-prosody-detection).

### 🧰 Skills

| | |
|---|---|
| **LLMs and agents** | Hugging Face Transformers, LoRA / PEFT fine-tuning, DPO, RAG, GraphRAG, FAISS, vector embeddings, LangChain, LangGraph, MCP, tool calling, multi-agent orchestration, agent evaluation |
| **Inference and ML systems** | vLLM, KV-cache-aware routing, model serving, inference optimization, quantization, llama.cpp, Ollama, latency profiling, multi-GPU serving |
| **Machine learning** | PyTorch, TensorFlow, scikit-learn, LightGBM, NLP, speech (Whisper), vision-language models, computer vision, multimodal learning, information retrieval, recommender systems |
| **Software development** | Python, C++, Java, SQL, Swift, JavaScript, FastAPI, Flask, React, Next.js, Node.js, Express, SwiftUI, object-oriented and system design |
| **Data, cloud and tools** | Docker, AWS, GCP, PostgreSQL, MongoDB, Apache Spark, Hadoop, ETL, Git, CI/CD, Claude Code |

**Coursework.** *UC San Diego:* Systems for LLMs & AI Agents, Statistical NLP (LLM post-training), Unsupervised Learning. 
*SPIT:* Machine Learning, Foundations of Data Science, Algorithms, Data Structures, Operating Systems, Distributed Computing, Computer Networks, Database Management Systems, Software Engineering, Linear Algebra, Probability & Statistics.
