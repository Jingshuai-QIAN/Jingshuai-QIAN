# Hi, I'm Jingshuai Qian

**English** · [简体中文](README.zh.md)

I'm pursuing a master's degree in Artificial Intelligence at Nanyang Technological University. I earned my bachelor's degree in Data Science and Big Data Technology from The Chinese University of Hong Kong, Shenzhen. My main focus is **building AI agents**.

## Projects

### Curia: A multi-agent investment decision system

During my internship at the Yangtze Delta Region Institute of Tsinghua University, Zhejiang, I independently built a five-stage LangGraph workflow to generate and explain trade recommendations for China's A-share market. To catch missing scores or explanations, I checked each batch against the input list and added retries, batch splitting, and rule-based fallbacks.

In a backtest spanning 76 decision days, the two agents completed **15,097 of 15,110 individual stock analyses (99.91%)**. Rules covered the remaining 13. Retrying and splitting batches increased model calls by about 32% compared with one call per batch.

*I can’t share the repository link under my internship NDA.*

### PaperGap: Question answering and evidence retrieval for research papers

For this team project, I built the retrieval corpus and evaluated chunking strategies. I split 1,584 QASPER papers into 28,617 passages, keeping each within a single section and assigning stable IDs so readers could trace citations to the original text.

I compared chunking strategies on the same 200 questions to balance evidence coverage against context length. With our chosen strategy, the top five passages retrieved by BM25 contained **all annotated evidence for 125 of 200 questions (62.5%)**.

[PaperGap on GitHub](https://github.com/CodeByVish/papergap-rag)

## Skills

- **AI agent development**: Python, LangGraph, model APIs, Pydantic, retries, checkpoint recovery, retrieval-augmented generation (RAG)
- **Data processing and model training**: SQL, NumPy, pandas, PyTorch
- **AI-assisted development**: Codex, DeepSeek Harness, Pi, cross-platform Agent Skills
- **Version control and collaboration**: Git, GitHub

## Blog

The [Python AI Lab](https://github.com/Jingshuai-QIAN/python-ai-lab/blob/main/README.md) series uses runnable examples to teach Python techniques for building AI applications.

- [Pydantic: turning an LLM's string response into a dependable object](https://github.com/Jingshuai-QIAN/python-ai-lab/blob/main/types_and_data/pydantic_structured_output/notes.md)

## Contact me

[LinkedIn](https://www.linkedin.com/in/jingshuai-qian-b8b82b450) · [jingshuaiqian@outlook.com](mailto:jingshuaiqian@outlook.com)
