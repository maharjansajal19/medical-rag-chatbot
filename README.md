# MediBot — Medical Chatbot using RAG & LLM
 
A medical question-answering chatbot built with **Retrieval-Augmented Generation (RAG)**. It reads medical PDF documents, stores them as vector embeddings, and answers user queries using **LLaMA 3.1** via Groq API.

---
 
## Tech Stack
 
| Tool | Purpose |
|------|---------|
| LangChain | RAG pipeline & chaining |
| FAISS | Vector store for embeddings |
| HuggingFace (`all-MiniLM-L6-v2`) | Sentence embeddings |
| Groq (`llama-3.1-8b-instant`) | LLM for response generation |
| Streamlit | Chat UI |
| PyPDF | PDF loading |
 
---

## Project Structure
 
```
medical-rag-chatbot/
│
├── data/                         # Place your medical PDF files here
├── vectorstore/                  # Auto-generated FAISS embeddings (not pushed to GitHub)
├── create_memory_for_llm.py      # Setup memory for LLM (Vector Database)
├── connect_memory_with_llm.py    # Connect Memory with LLM
├── medibot.py                    # CLI version of the chatbot and Streamlit web app
├── requirements.txt              # Python dependencies
└── .env                          # API keys (not pushed to GitHub)
```
 
---

## Setup & Installation
 
### 1. Clone the repository
```bash
git clone https://github.com/yourusername/medical-rag-chatbot.git
cd medical-rag-chatbot
```
 
### 2. Create and activate virtual environment
```bash
python -m venv env
source env/bin/activate        # On Windows: env\Scripts\activate
```
 
### 3. Install dependencies
```bash
pip install -r requirements.txt
```
 
### 4. Add your API key
Create a `.env` file in the root directory:
```
GROQ_API_KEY=your_groq_api_key_here
```
Get your free API key at [console.groq.com](https://console.groq.com)
 
### 5. Add PDF files
Place your medical PDF documents inside the `data/` folder.

---

## Run the App
 
### Streamlit Web App
```bash
streamlit run app.py
```
 
### CLI Version
```bash
python medibot.py
```
 
---
 
## How It Works
 
1. **Ingest** — PDFs are loaded, split into chunks, and embedded using HuggingFace
2. **Store** — Embeddings are saved locally using FAISS
3. **Query** — User question is matched against stored chunks (top 3)
4. **Answer** — Retrieved context is passed to LLaMA 3.1 via Groq to generate a response
---
