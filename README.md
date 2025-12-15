\# Agentic Routing with RAG and LLM-only Responses



A simple example of an agentic routing layer that receives a user query and decides whether to respond using Retrieval-Augmented Generation (RAG) or only a Large Language Model (LLM).



\## Pipeline



Documents (.pdf) → document loader → chunking → FAISS vector database → similarity scoring → agentic routing (threshold comparison) → RAG (context + LLM) / LLM-only



\## Knowledge Base



The FAISS vector database contains documents related to AI governance:



\- \*\*NIST AI Risk Management Framework (AI RMF 1.0)\*\*

&nbsp; https://www.nist.gov/itl/ai-risk-management-framework



\- \*\*EU Artificial Intelligence Act (Regulation (EU) 2024/1689)\*\*

&nbsp; https://eur-lex.europa.eu/



\## Requirements



To run the notebook, an OpenAI API key is required.



\### Environment Setup



1\. Create a `.env` file in the project root directory

2\. Add the following variable:



OPENAI\_API\_KEY=your\_api\_key\_here



Without this variable, the notebook can be viewed but cannot be executed.



\### Python Dependencies



Python 3.10+ is required, along with the following packages:



pip install

openai

python-dotenv

langchain

langchain-community

langchain-openai

langchain-text-splitters

faiss-cpu

pypdf

