# Saami Abdul Samad

AI/ML engineer in Chicago. I build LLM and machine learning systems, with a focus on checking whether their output is right.

MS Computer Science, DePaul University · Open to roles across the US · [saami@myjobitmail.com](mailto:saami@myjobitmail.com)

## Projects

### [ClinAudit](https://github.com/saamiabdulsamad1234/ClinAudit-AI): hallucination detection for clinical notes

Checks an AI-written note against the source record, sentence by sentence, and shows the source sentence behind each flag.

- On 140 held-out ACI-Bench notes: caught 85.9% of planted errors, with an estimated 11% of sentences falsely flagged
- Rules engine with optional NLI and LLM backends, API, CLI, Docker, 75 tests
- The README covers what still fails and why it is not ready for clinical use

`Python` `FastAPI` `NLI` `BM25` `Docker` `GitHub Actions`

### [FinSight MCP](https://github.com/saamiabdulsamad1234/FinSight-MCP): agents over SEC filings and market data

Two LangGraph agents that get data only through four MCP servers.

- Reads 10-K figures and text from SEC EDGAR and prices from Yahoo Finance
- Flags any figure in an answer that no tool returned
- Tested end to end over real MCP connections; live evaluation script included, results not yet published

`Python` `MCP` `LangGraph` `FastAPI` `Gemini`

### [Sepsis-Sentinel](https://github.com/saamiabdulsamad1234/sepsis-rag-cdss): sepsis early-warning pipeline and case review demo

- Training pipeline for hourly ICU data with subject-level splits, calibration and tests for data leakage
- Demo with SOFA scoring in code and cited guideline retrieval
- MIMIC-IV data is restricted, so no patient data, trained model or results are published

`Python` `XGBoost` `scikit-learn` `Chroma` `OpenAI` `Streamlit`
