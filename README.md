# 🚀 RAG Customer Support Assistant
💡 AI-powered chatbot that reads PDFs, retrieves relevant information, and generates accurate responses using RAG + LangGraph.
---
## ✨ Key Features
- 📄 PDF-based knowledge retrieval  
- 🔍 Semantic search using embeddings  
- 🧠 Context-aware AI responses  
- 🔄 LangGraph workflow (decision making)  
-👩‍💻 Human-in-the-Loop (HITL) escalation  
---
## 🧠 How It Works
PDF → Chunk → Embedding → ChromaDB  
User Query → Retrieve → LLM → Answer → HITL  
---
## ⚙️ Tech Stack
Python • LangChain • LangGraph • ChromaDB • Streamlit  
--
## ▶️ Run
```bash
pip install -r requirements.txt
streamlit run app.py
