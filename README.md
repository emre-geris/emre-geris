# Hi, I'm Emre 👋

Final-year Computer Engineering student in Istanbul, working on LLM systems: routing, RAG, agents and evaluation. I care about measured results, so each project below reports its numbers on held-out data.

## Projects

**[Query-Based Document Understanding](https://github.com/emre-geris/query-based-document-understanding)** · capstone, 3-person team<br>
A router that picks text (OCR + LLM), vision (VLM) or hybrid processing per question. On 2,321 held-out questions from DocVQA, InfographicVQA, ChartQA and TAT-DQA it matches always-hybrid accuracy (85.0 vs 84.2) at 32% lower end-to-end latency. Paper submitted to SAUCIS.

`Python` `Qwen3.5 (vLLM)` `PP-OCRv5` `LightGBM` `uv` `CI`

**[Şehir Masası](https://github.com/emre-geris/municipal-complaint-triage-system)** · municipal complaint triage<br>
Citizens file complaints; a local LLM classifies category, priority and department with a reason and confidence, analyzes photos, masks personal data and groups duplicates. Staff work from a live triage console. One-command Docker setup.

`FastAPI` `Ollama` `Structured outputs` `Embeddings` `Docker`

**[Water Quality Monitoring](https://github.com/emre-geris/water-quality-monitoring-system)** · anomaly detection on 10+ years of USGS data<br>
Multi-source pipeline (USGS, NASA POWER, EPA, OpenAQ) for anomaly detection, cause attribution and alarms on a 9-station river chain. Catches 9 of 10 documented pollution events, validated with leave-one-event-out tests. 1st place, Gedik CS Honors '26.

`Python` `scikit-learn` `XGBoost` `SARIMA` `LSTM` `pandas`

## Stack
Python · scikit-learn / TensorFlow · LangChain / LangGraph · RAG · vLLM / Ollama · FastAPI · SQL · Docker

📫 [LinkedIn](https://www.linkedin.com/in/emre-geris)
