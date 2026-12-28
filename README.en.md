# Fernando Marciano

🇧🇷 [Português](README.md)  ·  🇬🇧 **English**

**Data Scientist & AI Engineer** | Rio de Janeiro, Brazil
*M.Sc. in Electrical Engineering (AI & Machine Learning) [COPPE - UFRJ] · B.Sc. in Physics [UERJ]*

> 📂 **Portfolio with results:** [github.com/fernandopmarciano/Portfolio](https://github.com/fernandopmarciano/Portfolio/blob/main/README.en.md)

---

## Summary

**Machine Learning & Deep Learning** — Classification, NLP, Computer Vision and Time Series.

**Local AI systems** — LLM assistants and agents running on the user's own hardware, hybrid RAG and speech synthesis: privacy under the LGPD (Brazilian data protection law) and zero API cost.

---

## Featured projects

### AVTP — Fully Private Virtual Assistant
> AI assistant running 100% on local hardware — LLM, RAG, prompt injection defense, voice and custom tools, with no cloud and no API cost.

- Local LLM served with llama.cpp/Vulkan on an RX 6600 graphics card (8 GB). [ :( ]

**Engineering highlights:**
- Qwen3-8B at **34.85 ± 0.03 tok/s** on a consumer GPU (RX 6600);
- **Speculative decoding** with a gain of **+33.1% ± 3.0%** in tok/s, on tool-calling tasks (measured with Qwen2.5-7B);
- **1,511 automated tests**, including prompt injection defense;
- No paid AI API: only energy, estimated at **R$ 8/month**.

### Hermes — Personal Assistant on Telegram
> Personal agent running 24/7 with expense tracking, calendar and automations.
- 12 skills, 8 cron jobs and 118 of 124 E2E tests passing.

### FM IA Solutions — AI Platform
> Complete website with an LLM chatbot, Text-to-Speech and an admin panel.
- Chatbot with real-time streaming, progressive rate limiting and conversation logs;
- Text-to-Speech with Google Cloud WaveNet (natural pt-BR voice);
- Server-side architecture to protect API keys;
- LGPD compliant.

---

## Machine Learning & Data Science

| Project | Area | Stack | Result |
|---------|------|-------|--------|
| **Master's Dissertation (collaboration with ATLAS/CERN)** | Semi-supervised learning / Particle physics | PCA, Kohonen self-organizing map, K-Means | ["Semi-supervised learning for offline filtering in a low-resolution region of a finely segmented calorimeter"](https://github.com/fernandopmarciano/Portfolio/blob/main/dissertacao-mestrado/README.en.md): offline electron filtering with LHC collision data |
| **Market Forecast** | Time series / Finance | XGBoost, LightGBM, CatBoost, walk-forward | Under re-evaluation |
| **Fraud Detection** | Imbalanced classification | Random Forest, XGBoost, LightGBM | PR-AUC: test 0.439 ± 0.022; validation 0.508 ± 0.013 |
| **Logo Forgery Detection** | Computer Vision | Siamese Networks, EfficientNetV2-S, FAISS | Brand recognition: AUC-ROC 0.957 ± 0.012; Recall@1 94.22% ± 2.80% |
| **NLP Sentiment** | NLP / Finance | TF-IDF → Word2Vec → BERT → FinBERT | Accuracy: test 92.94% ± 0.88%; validation 93.52% ± 0.31%; external validation 75.20% ± 0.52% |
| **Rocket Landing RL** | Reinforcement Learning | simulation built from scratch, multitask PPO, Gymnasium | Success rate of 99.84% on 11 challenges. [Play in the browser](https://fernandopmarciano.github.io/Portfolio/rocket-landing-rl/simulador/web/) |
| **Pokémon TCG Agent** | Agents / Measurement methodology | Python, cabt engine, replicates, Welch's test | The deck list alone wins 89.2% of the matches |

> Backtest/simulation results are educational and are not investment advice.

---

## Stack

**ML / DL:** Python, PyTorch, scikit-learn, TensorFlow, XGBoost, LightGBM, CatBoost, Hugging Face, FAISS

**Reinforcement learning:** PPO, Gymnasium, Stable-Baselines3, genetic algorithms

**Local AI:** llama.cpp, Vulkan, speculative decoding, hybrid RAG, GGUF quantization

**Generative AI:** Groq (Llama 3.3 70B), Google Gemini, Google Cloud TTS, SSE streaming

**Web & Full-Stack:** Next.js, React, TypeScript, Node.js, Tailwind CSS, Supabase

**Infra:** Docker, Railway, Vercel, Google Cloud, GitHub

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fernandomarciano-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernandomarciano/)
[![Email](https://img.shields.io/badge/Email-fe.pmarciano%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:fe.pmarciano@gmail.com)
