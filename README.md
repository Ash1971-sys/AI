# AI project guide

## Overview

Choose a starting point for a task, a document or a product listing. This repository indexes three projects and links to the code for each one.

## Tech stack

| Input | Project | Tools |
| --- | --- | --- |
| Task description | [AgentOS](https://github.com/Ash1971-sys/Devpost_AgentOS) | Python, Google ADK, MCP |
| PDF and question | [Document retrieval](https://github.com/Ash1971-sys/Rag) | Jupyter, LangChain, Chroma |
| Product listing | [Price prediction](https://github.com/Ash1971-sys/Amazon-ML-challenge) | Python, scikit-learn, XGBoost |

## Quick start

Try the retrieval example in a Python virtual environment. This index has no separate application.

```sh
git clone https://github.com/Ash1971-sys/Rag.git
cd Rag
python -m pip install notebook langchain-community langchain-text-splitters pymupdf sentence-transformers chromadb scikit-learn
python -m notebook pdf_loader.ipynb
```

Review the setup cells and replace the notebook’s local paths with a PDF you can use. Run the cells in order.

## Preview

**Example search** · Ask “When is the fee due?” about a document containing a payment deadline. Check whether the returned passage includes the date, even if the wording differs.

<!-- Add a screenshot of a query and its top passage from a public sample PDF. -->
