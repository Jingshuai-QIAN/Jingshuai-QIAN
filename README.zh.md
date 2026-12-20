# 你好，我是钱璟帅

[English](README.md) · **简体中文**

我在南洋理工大学攻读人工智能硕士学位，本科毕业于香港中文大学（深圳）数据科学与大数据技术专业。目前，我的主要兴趣是 **AI Agent 开发**。

## 代表项目

### Curia 多 Agent 投资决策系统

在浙江清华长三角研究院实习期间，我用 LangGraph 独立搭建了五阶段工作流，生成 A 股交易建议及理由。为避免选股 Agent 批量分析时遗漏评分或理由，我按输入清单核对结果，发现缺项就重试、拆批，最后由规则兜底。

在覆盖 76 个决策日的回测中，两路 Agent 完成了 **15,097 / 15,110 条逐股分析（99.91%）**，其余 13 条由规则补齐。与每批只调用一次模型相比，重试和拆批使模型调用次数增加了约 32%。

*受实习保密协议限制，无法公开仓库链接。*

### PaperGap 论文问答与证据检索

在这个团队项目中，我负责构建检索语料库和评估分块方案。我将 QASPER 的 1,584 篇论文按章节切分为 28,617 个段落，为每段分配稳定的 ID，方便读者根据引用查找原文。

为兼顾证据覆盖率和上下文长度，我用同一组 200 道题比较了不同分块方案。采用团队选定的方案后，BM25 为每道题返回排名最高的 5 个段落。**有 125 道题（62.5%）的全部标注证据都在这 5 段里**。

[PaperGap 的 GitHub 仓库](https://github.com/CodeByVish/papergap-rag)

## 技术能力

- **Agent 开发**：Python、LangGraph、模型 API 调用、Pydantic、失败重试、断点续跑、RAG。
- **数据处理与模型训练**：SQL、NumPy、pandas、PyTorch。
- **AI 辅助开发**：Codex、DeepSeek Harness、Pi、跨平台 Agent Skills。
- **版本控制与协作**：Git、GitHub。

## 博客

[Python AI Lab](https://github.com/Jingshuai-QIAN/python-ai-lab/blob/main/README.zh.md) 系列用可运行的示例介绍 AI 应用开发所需的 Python 技巧。

- [Pydantic：把 LLM 的字符串响应变成可靠对象](https://github.com/Jingshuai-QIAN/python-ai-lab/blob/main/types_and_data/pydantic_structured_output/notes.zh.md)

## 联系我

[LinkedIn](https://www.linkedin.com/in/jingshuai-qian-b8b82b450) · [jingshuaiqian@outlook.com](mailto:jingshuaiqian@outlook.com)
