
#  RAG Assignment – Retrieval-Augmented Generation with LangChain (No API Key)

This project demonstrates a complete Retrieval-Augmented Generation (RAG) pipeline using **LangChain**, **FAISS**, and **HuggingFace models** — all running **locally in Google Colab** with **no OpenAI API key required**.

---

##  Tasks Covered

###  Task 3 – RAG Pipeline Setup
- Loaded a local PDF (e.g., `Attention.pdf`)
- Split document into chunks
- Converted chunks into embeddings using `sentence-transformers`
- Stored them in FAISS vector store
- Loaded a HuggingFace LLM (`flan-t5-base`)
- Connected retriever + LLM in a `RetrievalQA` chain

###  Task 4 – Testing with Queries
- Asked 5 academic queries from the document
- Logged RAG answers and the retrieved chunks
- Compared with raw LLM answers (no retrieval)

###  Task 5 – Prompt Customization
- Formatted answers in bullet points
- Added source citations like `[Source: Chunk 1]`
- Included disclaimer: *"This answer is based on retrieved chunks..."*

---

##  Files Included

| File               | Description                                     |
|--------------------|-------------------------------------------------|
| `rag_pipeline.ipynb` | Google Colab notebook with all code & output   |
| `Attention.pdf`    | PDF document used in the pipeline               |
| `outputs.txt`      | Task 4 output log of answers & chunks |
| `README.md`        | You're reading it!                              |

---

##  How to Run the Code (Colab)

1. Open `rag_pipeline.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Upload your own `PDF` or use `Attention.pdf`
3. Run all cells step-by-step

 No installation required on your system!

---

##  Dependencies (auto-installed in notebook)

```bash
pip install langchain==0.1.13
pip install faiss-cpu
pip install sentence-transformers
pip install transformers
pip install pypdf
```

---

##  Sample Questions Used (Task 4)

- What is attention mechanism?
- Why is attention important in deep learning?
- What are the main types of attention models?
- Explain the concept of self-attention.
- How does attention differ from traditional RNNs or CNNs?

Each question was answered:
-  Using RAG (context-aware)
-  With retrieved chunks logged
-  Compared to raw LLM output

---

##  Output Format Example

```
 Question: What is attention mechanism?

 Answer:
- Attention allows models to focus on specific parts of the input
- It improves performance in NLP and vision tasks
[Source: Chunk 2]

 Retrieved Chunks:
--- Chunk 2 ---
Attention is a mechanism that enables models to weigh the importance...

 Disclaimer: This answer is based on retrieved chunks and may not be exhaustive.
```

---

##  Author & Credits

- Assignment by: *Machine Learning Online Course*
- Completed by: *[Your Name Here]*
- Powered by: HuggingFace, LangChain, Colab

---

##  License

This project is for academic and learning purposes only.
