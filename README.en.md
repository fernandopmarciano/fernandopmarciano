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
- TTFT of **~32–140 ms** and **~37 tok/s** on a consumer GPU (RX 6600);
- **Speculative decoding** with a gain of **+33.1% ± 3.2%** in tok/s, on tool-calling tasks (95% CI);
- **~975 tests**: E2E, smoke and security;
- Operating cost of **R$ 0/month** (everything local).

### Hermes — Personal Assistant on Telegram
> Personal agent running 24/7 with expense tracking, calendar and automations.
- 12 skills and 8 cron jobs.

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
| **Market Forecast** | Time series / Finance | CatBoost, Optuna, Time-Series CV | IBOVESPA direction correct on 59.5% ± 2.1% of days; with trade filtering, Sharpe 2.45 ± 0.66 (backtest 2017–2024) |
| **Fraud Detection** | Imbalanced classification | Random Forest, XGBoost, LightGBM | RF PR-AUC 0.9987 ± 0.0037 (PaySim Kaggle database, 6.3M transactions, 0.13% fraud) |
| **Logo Forgery Detection** | Computer Vision | Siamese Networks, EfficientNetV2-S, FAISS | AUC-ROC 0.957 ± 0.020, Recall@1 94.4% ± 1.4% (FlickrLogos-27 Kaggle database) |
| **NLP Sentiment** | NLP / Finance | TF-IDF → Word2Vec → BERT → FinBERT | Fine-tuned FinBERT: 93.8% ± 1.8% accuracy, against 83.1% ± 3.0% for SVM with TF-IDF (Financial PhraseBank Kaggle database, 3,453 sentences, 3 classes) |
| **Rocket Landing RL** | Reinforcement Learning | simulation built from scratch, multitask PPO, Gymnasium | Success rate of 99.72% ± 0.03% on 12 challenges, against 99.93% ± 0.02% for the classical controller |
| **Pokémon TCG Agent** | Agents / Measurement methodology | Python, cabt engine, replicates with 95% CI, Welch's test | Pokémon TCG AI Battle Challenge (Strategy track, closed on September 13, 2026): 37 pp of win rate attributed to the agent belonged to the cards; with no policy on either side, the deck list alone wins 89.2% ± 1.2% |

> ± is the margin of the 95% CI. Backtest/simulation results are educational and are not investment advice.

---

## Stack

**ML / DL:** Python, PyTorch, scikit-learn, TensorFlow, XGBoost, Hugging Face, FAISS

**Local AI:** llama.cpp, Vulkan, speculative decoding, hybrid RAG, GGUF quantization

**Generative AI:** Groq (Llama 3.3 70B), Google Gemini, Google Cloud TTS, SSE streaming

**Web & Full-Stack:** Next.js, React, TypeScript, Node.js, Tailwind CSS, Supabase

**Infra:** Docker, Railway, Vercel, Google Cloud, GitHub

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fernandomarciano-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernandomarciano/)
[![Email](https://img.shields.io/badge/Email-fe.pmarciano%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:fe.pmarciano@gmail.com)
