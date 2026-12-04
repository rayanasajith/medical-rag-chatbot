# 🩺 Medical RAG Chatbot

A retrieval-augmented generation (RAG) chatbot that answers medical questions using a clinical treatment guidelines PDF. It finds the most relevant sections of the document, summarizes them in plain language, and cites the page numbers it used.

> ⚠️ **Disclaimer:** This project is for educational purposes only. It is not medical advice and must not be used for diagnosis or treatment. Always consult a qualified doctor.

---

## ✨ Features

- **PDF question answering:** ask questions in plain English about the contents of a medical guidelines document
- **Grounded answers:** the model only answers from retrieved text and says *"I couldn't find this in the guidelines"* when the answer isn't there
- **Page citations:** every answer points to the PDF pages it came from
- **Plain-language summaries:** answers are summarized rather than copied word for word
- **Conversation memory:** remembers the last 5 exchanges
- **Query rewriting:** follow-up questions like *"How is it treated?"* are rewritten into standalone search queries using the chat history
- **Evaluation with RAGAS:** answer quality measured with faithfulness and answer relevancy metrics

---

## 🧠 How it works

```
PDF → text extraction → chunking → embeddings → ChromaDB
                                                    │
User question → query rewriting → similarity search ┘
                                        │
                              top 5 relevant chunks
                                        │
                     Gemini (summarize + cite pages) → answer
```

1. **Ingestion:** the PDF is read page by page with PyPDF2 and split into 400-word chunks with 50-word overlap.
2. **Embedding:** each chunk is embedded with `all-MiniLM-L6-v2` (Sentence Transformers) and stored in ChromaDB along with its page number.
3. **Query rewriting:** Gemini turns the user's message into a standalone search query, using the conversation history.
4. **Retrieval:** the 5 most similar chunks are retrieved.
5. **Generation:** Gemini answers using only those chunks, summarizes in plain language, and cites page numbers.

---

## 🛠️ Tech stack

| Component | Tool |
|---|---|
| LLM | Google Gemini (`gemini-3.5-flash-lite`) |
| Embeddings | Sentence Transformers (`all-MiniLM-L6-v2`) |
| Vector database | ChromaDB |
| PDF parsing | PyPDF2 |
| Evaluation | RAGAS |
| Environment | Google Colab |

---

## 🚀 Getting started

### 1. Open the notebook
Click the **Open in Colab** badge above.

### 2. Get a Gemini API key
Create a free key at [Google AI Studio](https://aistudio.google.com/).

### 3. Add the key to Colab Secrets
In Colab, click the 🔑 **Secrets** icon in the left sidebar and add:
- **Name:** `GEMINI_API_KEY`
- **Value:** your API key
- Turn on **Notebook access**

> Never paste your API key directly into the code.

### 4. Add the PDF
This project uses the **Standard Treatment Guidelines: A Manual for Medical Therapeutics (First Edition, 2013)** published by Gujarat Medical Services Corporation Limited, Health & Family Welfare Department, Government of Gujarat. The PDF is not included in this repo. Download it from an official source, then in Colab:
- create a folder called `data` inside `/content`
- upload the PDF into `/content/data/`

Any other medical PDF should work too. Just place it in the same folder.

### 5. Run the cells in order
| Cell | What it does |
|---|---|
| 1 | Installs dependencies |
| 2 | Reads the PDF and builds the vector database |
| 3 | Defines the chatbot |
| 4 | Interactive chat (type `exit` to quit) |
| 5 | Runs a fixed set of test questions |
| 6 | Evaluates the answers with RAGAS |

---


## 📊 Evaluation

Answers were evaluated with [RAGAS] using Gemini as the judge model:

- **Faithfulness:** is the answer supported by the retrieved text? (detects hallucination)
- **Answer relevancy:** does the answer address the question?

Results on 9 test questions (direct questions, follow-ups, an everyday-language question, and one intentionally out-of-scope question):

| Metric | Score |
|---|---|
| Faithfulness | 0.61 |
| Answer relevancy | 0.77 |
| Questions answered | 6 / 9 |

Direct questions about specific conditions scored highest (faithfulness 0.75–0.87). "Not found" answers are excluded from scoring and reported separately. The out-of-scope question was correctly refused.

---

## ⚠️ Limitations

- **Follow-up questions** can still retrieve the wrong sections when query rewriting fails, which leads to "not found" answers.
- **Symptom-style questions** ("I have a fever and keep vomiting") work less well than questions about specific conditions, because the guidelines are organized by disease.
- **PDF extraction:** PyPDF2 sometimes merges words or breaks tables, which can lower retrieval quality.
- **Outdated source:** the guidelines are from 2013 and don't reflect newer treatments or diseases.
- **In-memory database:** the vector database is rebuilt every time the notebook runs.
- **Free-tier limits:** Gemini may occasionally return rate-limit or "high demand" errors. The code retries automatically.

---

## 🔮 Future improvements

- Web interface with Streamlit or Gradio
- Persistent ChromaDB storage
- Better PDF parsing (e.g. PyMuPDF) and table handling
- Hybrid search (keyword + semantic) and re-ranking
- Larger test set for evaluation
- Clickable page links in citations

---


