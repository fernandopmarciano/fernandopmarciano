# Fernando Marciano

🇧🇷 **Português**  ·  🇬🇧 [English](README.en.md)

**Data Scientist & AI Engineer** | Rio de Janeiro, Brasil
*M.Sc. em Engenharia Elétrica (IA & Machine Learning) [COPPE - UFRJ] · Bacharelado em Física [UERJ]*

> 📂 **Portfólio com resultados:** [github.com/fernandopmarciano/Portfolio](https://github.com/fernandopmarciano/Portfolio)

---

## Resumo

**Machine Learning & Deep Learning** — Classificação, NLP, Visão Computacional e Séries Temporais.

**Sistemas de IA local** — Assistentes e agentes com LLMs rodando no próprio hardware, RAG híbrido e síntese de voz: privacidade LGPD e custo zero de API.

---

## Projetos em destaque

### AVTP — Assistente Virtual Totalmente Privado
> Assistente de IA rodando 100% no hardware local — LLM, RAG, defesa contra prompt injection, voz e tools desenvolvidas, sem cloud e sem custo de API.

- LLM local servido com llama.cpp/Vulkan em uma placa de vídeo RX 6600 (8 GB). [ :( ]

**Destaques de engenharia:**
- TTFT **~32–140 ms** e **~37 tok/s** em GPU de consumo (RX 6600);
- **Speculative decoding** com ganho de **+33,1% ± 3,2%** em tok/s, em tarefas com ferramentas (IC 95%);
- **~975 testes** E2E, smoke test e de segurança;
- Custo operacional **R$ 0/mês** (tudo local).

### Hermes — Assistente Pessoal no Telegram
> Agente pessoal operando 24/7 com controle financeiro, agenda e automações.
- 12 skills e 8 cron jobs.

### FM IA Solutions — Plataforma de IA
> Site completo com chatbot inteligente (LLM), Text-to-Speech e painel administrativo.
- Chatbot com streaming em tempo real, rate limiting progressivo e log de conversas;
- Text-to-Speech com Google Cloud WaveNet (voz natural pt-BR);
- Arquitetura server-side para proteção de API keys;
- Segue LGPD.

---

## Machine Learning & Data Science

| Projeto | Área | Stack | Resultado |
|---------|------|-------|-----------|
| **Market Forecast** | Séries temporais / Finanças | CatBoost, Optuna, Time-Series CV | Direção do IBOVESPA correta em 59,5% ± 2,1% dos dias; com filtro de operações, Sharpe 2,45 ± 0,66 (backtest 2017–2024) |
| **Fraud Detection** | Classificação desbalanceada | Random Forest, XGBoost, LightGBM | RF PR-AUC 0,9987 ± 0,0037 (PaySim Kaggle database, 6,3M transações, 0,13% de fraude) |
| **Logo Forgery Detection** | Computer Vision | Siamese Networks, EfficientNetV2-S, FAISS | AUC-ROC 0,957 ± 0,020, Recall@1 94,4% ± 1,4% (FlickrLogos-27 Kaggle database) |
| **NLP Sentiment** | NLP / Finanças | TF-IDF → Word2Vec → BERT → FinBERT | FinBERT ajustado: 93,8% ± 1,8% de acurácia, contra 83,1% ± 3,0% do SVM com TF-IDF (Financial PhraseBank Kaggle database, 4.846 sentenças, 3 classes) |
| **Rocket Landing RL** | Reinforcement Learning | simulação criada do zero, PPO multitarefa, Gymnasium | Sucesso de 99,72% ± 0,03% em 12 desafios, contra 99,93% ± 0,02% do controlador clássico |
| **Pokémon TCG Agent** | Agentes / Metodologia de medição | Python, engine cabt, replicatas com IC 95%, teste de Welch | Pokémon TCG AI Battle Challenge (trilha Strategy, encerrada em 13/09/2026): 37 pp de vitória atribuídos ao agente pertenciam às cartas; sem política dos dois lados, a lista sozinha vence 89,2% ± 1,2% |

> ± é a margem do IC 95%. Resultados de backtest/simulação são educacionais e não constituem recomendação de investimento.

---

## Stack

**ML / DL:** Python, PyTorch, scikit-learn, TensorFlow, XGBoost, Hugging Face, FAISS

**IA local:** llama.cpp, Vulkan, speculative decoding, RAG híbrido, quantização GGUF

**IA Generativa:** Groq (Llama 3.3 70B), Google Gemini, Google Cloud TTS, streaming SSE

**Web & Full-Stack:** Next.js, React, TypeScript, Node.js, Tailwind CSS, Supabase

**Infra:** Docker, Railway, Vercel, Google Cloud, GitHub

---

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fernandomarciano-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernandomarciano/)
[![Email](https://img.shields.io/badge/Email-fe.pmarciano%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:fe.pmarciano@gmail.com)
