# LangChainAcademy

A collection of projects, hands-on exercises, and implementations developed as part of LangChain Academy courses, focusing on LangChain, LangGraph, and Agentic AI.

## Introduction to LangChain (Python)

[LangChain Academy course](https://academy.langchain.com/courses/take/foundation-introduction-to-langchain-python/)

- [Module 1](lca-lc-foundations/module1): foundational models, prompting, tools, web search, memory, multimodal messages, and a personal chef agent.

These are course-based learning exercises. Configure your own API credentials locally before running the examples. Notebook execution outputs are included so examples can be viewed without rerunning them. Sensitive execution details are redacted.

## LangSmith Tracing & Observability

The Personal Chef agent uses a web search tool to find recipes based on leftover ingredients. This LangSmith trace shows the model-to-tool-to-model execution flow, the search query, recipe suggestions, and run-level latency, token usage, and estimated cost.

![Personal Chef LangSmith trace](lca-lc-foundations/module1/assets/PersonalChefLangSmithTraces.webp)
