<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:0f172a,100:2563eb&section=header&text=Shazil%20Katchhi&fontColor=ffffff&fontSize=38&fontAlignY=38" alt="Shazil Katchhi" width="100%"/>

**I build AI systems that understand language, and the production pipelines underneath.**

M.Sc. Artificial Intelligence student at BTU Cottbus-Senftenberg · based in Berlin · open to working-student roles & internships.

[![Portfolio](https://img.shields.io/badge/Portfolio-shazil--katchhi.vercel.app-2563eb?style=flat-square)](https://shazil-katchhi.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shazil%20Katchhi-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shazil-katchhi)
[![Email](https://img.shields.io/badge/Email-skkatchhi61%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:skkatchhi61@gmail.com)
[![IEEE](https://img.shields.io/badge/IEEE%20Xplore-ESCI%202025-00629b?style=flat-square)](https://ieeexplore.ieee.org/document/10988379)

</div>

## About

- NLP and large language models: agentic AI, RAG pipelines, LLM fine-tuning, and the production systems (APIs, data layers) that make them real.
- I like problems where LLMs meet real constraints: cost, latency, hallucination, limited data.
- B.Eng. Computer Science & Engineering (AI & ML), University of Mumbai; now M.Sc. AI at BTU Cottbus-Senftenberg.
- Co-author of an [IEEE Xplore paper](https://ieeexplore.ieee.org/document/10988379) (ESCI 2025) on sign-language-to-speech (91% gesture accuracy in the pipeline).
- Recently: AI Engineering Intern at Echocene, Berlin (Jun-Dec 2026), working across a Python backend, SQL data layer, APIs and a TypeScript frontend.
- Languages spoken: English, German, Hindi.

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**rag-eval-harness**](https://github.com/mrchikoo/rag-eval-harness) | Hybrid RAG (BM25 + FAISS + cross-encoder rerank) with a reproducible eval suite: retrieval quality on BEIR, answer accuracy and hallucination rate on HotpotQA, latency, bootstrap confidence intervals and calibrated LLM judges. Fully local (Ollama), no API keys. Finding: rerankers hurt on BEIR but help multi-hop QA. | Python, FAISS, bm25s, RAGAS, Arize Phoenix, Ollama |
| [**german-llm-finetune**](https://github.com/mrchikoo/german-llm-finetune) | LoRA fine-tune of Qwen2.5-1.5B for German support-ticket triage, lifting category accuracy 63%→88% over a zero-shot baseline. Baselines, eval, and a FastAPI demo with automatic fallback. | Python, MLX, LoRA, FastAPI |
| [**job-posting-extractor**](https://github.com/mrchikoo/job-posting-extractor) | Hybrid rules + spaCy NER + LLM-fallback pipeline extracting structured fields (role type, hours/week, language level, salary, deadline) from German/English job postings, 0.92 micro-F1 on held-out data. CLI + FastAPI service, 100 passing tests. | Python, spaCy, Claude Haiku, FastAPI |
| [**german-tutor-agent**](https://github.com/mrchikoo/german-tutor-agent) | B1→B2 German tutor agent: SM-2 spaced repetition across 7 grammar/vocab areas, an LLM tool-use loop with an offline mock mode, and an optional Whisper-based pronunciation check. 124 passing tests, Dockerized. | Python, FastAPI, SQLite, faster-whisper, Docker |
| [**Ghenghis-Khan**](https://github.com/mrchikoo/Ghenghis-Khan) | Fully local PDF and document toolkit for macOS: convert, merge, remove pages, splice, compress. Nothing leaves your machine. | Python, PyQt6, pypdf, Ghostscript, LibreOffice |
| [**iPhoneOS-1-Emulation-iPhone-2G**](https://github.com/mrchikoo/iPhoneOS-1-Emulation-iPhone-2G) | Research project adding Wi-Fi to a 2007 iPhone OS 1 WebAssembly emulator: SDIO and Wi-Fi card model patches, network relay, browser proxy. Builds on Kelindi's [2007.mobile](https://2007.mobile/). | Python, WebAssembly (WAT), JavaScript |
| [**Sign-Language-to-speech-TPP-FPP-**](https://github.com/mrchikoo/Sign-Language-to-speech-TPP-FPP-) | Real-time Indian Sign Language recognition with spoken output; basis of the IEEE paper. | TensorFlow, MediaPipe, Transformer / CNN / LSTM |
| [**lead-outreach**](https://github.com/mrchikoo/lead-outreach) | Local web app that finds businesses on Google Maps in any city, collects their public contact emails and sends a pitch from your own Gmail. Windows installer or Docker. | Python, Flask, Selenium, Docker |

More, including the full write-ups, on the [portfolio site](https://shazil-katchhi.vercel.app).

## Toolkit

**Languages** &nbsp;
![Python](https://img.shields.io/badge/-Python-3776ab?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/-C%2FC%2B%2B-00599c?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479a1?style=flat-square&logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/-R-276dc3?style=flat-square&logo=r&logoColor=white)
![WebAssembly](https://img.shields.io/badge/-WebAssembly-654ff0?style=flat-square&logo=webassembly&logoColor=white)

**LLMs & NLP** &nbsp;
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![spaCy](https://img.shields.io/badge/-spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)

**ML and data** &nbsp;
![TensorFlow](https://img.shields.io/badge/-TensorFlow-ff6f00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-f7931e?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003b57?style=flat-square&logo=sqlite&logoColor=white)

**Tools and hardware** &nbsp;
![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-a22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-f05032?style=flat-square&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/-Jupyter-f37626?style=flat-square&logo=jupyter&logoColor=white)
![Node-RED](https://img.shields.io/badge/-Node--RED-8f0000?style=flat-square&logo=nodered&logoColor=white)

**Methods:** NLP, agentic AI, RAG, LLM fine-tuning, embedded ML / edge inference, data quality.

## Recognition

- Co-author, IEEE Xplore (ESCI 2025): [Gesture-to-Speech](https://ieeexplore.ieee.org/document/10988379)
- Top 5 nationally, Smart India Hackathon (Government of India), with a wearable translation device on a Raspberry Pi (team of 6)
- Chair, IEEE Student Chapter, MHSSCE

## Get in touch

Best reached by [email](mailto:skkatchhi61@gmail.com) or [LinkedIn](https://www.linkedin.com/in/shazil-katchhi). CV: [Shazil_Katchhi_CV.pdf](https://shazil-katchhi.vercel.app/Shazil_Katchhi_CV.pdf).

<img src="https://capsule-render.vercel.app/api?type=waving&height=80&color=0:2563eb,100:0f172a&section=footer" width="100%" alt=""/>
