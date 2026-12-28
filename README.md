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
- Qwen3-8B a **34,85 ± 0,03 tok/s** em GPU de consumo (RX 6600);
- **Speculative decoding** com ganho de **+33,1% ± 3,0%** em tok/s, em tarefas com ferramentas (medido com o Qwen2.5-7B);
- **1.511 testes** automáticos, incluindo os de defesa contra prompt injection;
- Sem API de IA paga: só a energia, estimada em **R$ 8/mês**.

### Hermes — Assistente Pessoal no Telegram
> Agente pessoal operando 24/7 com controle financeiro, agenda e automações.
- 12 skills, 8 cron jobs e 118 de 124 testes E2E passando.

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
| **Dissertação de Mestrado (colaboração com o ATLAS/CERN)** | Aprendizado semi-supervisionado / Física de partículas | PCA, mapa auto-organizável de Kohonen, K-Means | ["Aprendizado semi-supervisionado para filtragem offline em uma região de baixa resolução para um calorímetro finamente segmentado"](https://github.com/fernandopmarciano/Portfolio/tree/main/dissertacao-mestrado): filtragem *offline* de elétrons com dados de colisão do LHC |
| **Market Forecast** | Séries temporais / Finanças | XGBoost, LightGBM, CatBoost, walk-forward | Em reavaliação |
| **Fraud Detection** | Classificação desbalanceada | Random Forest, XGBoost, LightGBM | PR-AUC: teste 0,439 ± 0,022; validação 0,508 ± 0,013 |
| **Logo Forgery Detection** | Computer Vision | Siamese Networks, EfficientNetV2-S, FAISS | Reconhecimento de marcas: AUC-ROC 0,957 ± 0,012; Recall@1 94,22% ± 2,80% |
| **NLP Sentiment** | NLP / Finanças | TF-IDF → Word2Vec → BERT → FinBERT | Acurácia: teste 92,94% ± 0,88%; validação 93,52% ± 0,31%; validação externa 75,20% ± 0,52% |
| **Rocket Landing RL** | Reinforcement Learning | simulação criada do zero, PPO multitarefa, Gymnasium | Taxa de sucesso de 99,84% em 11 desafios. [Jogar no navegador](https://fernandopmarciano.github.io/Portfolio/rocket-landing-rl/simulador/web/) |
| **Pokémon TCG Agent** | Agentes / Metodologia de medição | Python, engine cabt, replicatas, teste de Welch | A lista de cartas sozinha vence 89,2% das partidas |

> Resultados de backtest/simulação são educacionais e não constituem recomendação de investimento.

---

## Stack

**ML / DL:** Python, PyTorch, scikit-learn, TensorFlow, XGBoost, LightGBM, CatBoost, Hugging Face, FAISS

**Aprendizado por reforço:** PPO, Gymnasium, Stable-Baselines3, algoritmos genéticos

**IA local:** llama.cpp, Vulkan, speculative decoding, RAG híbrido, quantização GGUF

**IA Generativa:** Groq (Llama 3.3 70B), Google Gemini, Google Cloud TTS, streaming SSE

**Web & Full-Stack:** Next.js, React, TypeScript, Node.js, Tailwind CSS, Supabase

**Infra:** Docker, Railway, Vercel, Google Cloud, GitHub

---

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fernandomarciano-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernandomarciano/)
[![Email](https://img.shields.io/badge/Email-fe.pmarciano%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:fe.pmarciano@gmail.com)
