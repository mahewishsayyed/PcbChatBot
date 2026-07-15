# 🤖 PCB ChatBot using RAG

An AI-powered chatbot that answers questions from uploaded **PCB (Printed Circuit Board)** documents using **Retrieval-Augmented Generation (RAG)**. The chatbot retrieves relevant information from PDFs using **FAISS** and generates accurate answers with **Llama 3.2 (Ollama)**.

---

## 🚀 Features

- 📄 Load PCB PDF documents
- ✂️ Split documents into semantic chunks
- 🔍 Store document embeddings using FAISS
- 🧠 Generate embeddings with Hugging Face
- 🤖 Query documents using Llama 3.2 via Ollama
- 💬 Answer only from the uploaded document
- ❌ Returns a fallback response if the answer is unavailable

---

## 🛠️ Tech Stack

- Python
- LangChain
- FAISS
- Hugging Face Embeddings
- Ollama
- Llama 3.2:1B
- PyPDF
- Jupyter Notebook

---

## 📁 Project Structure

```
PCB-ChatBot/
│── pcbChatBot.ipynb      # Main notebook
│── data/                 # PDF documents
│── README.md
│── requirements.txt
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/PCB-ChatBot.git
cd PCB-ChatBot
```

### 2. Create a virtual environment (Optional)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 📥 Install Ollama

Download Ollama from:

https://ollama.com/download

Pull the model:

```bash
ollama pull llama3.2:1b
```

Run the model:

```bash
ollama run llama3.2:1b
```

---

## ▶️ Usage

1. Place your PCB PDF inside the project directory.
2. Open `pcbChatBot.ipynb`.
3. Run all notebook cells.
4. Enter your query.
5. The chatbot retrieves the most relevant document chunks and generates an answer.

---

## 🧠 How It Works

```
PDF
   │
   ▼
PyPDFLoader
   │
   ▼
Text Splitter
   │
   ▼
Hugging Face Embeddings
   │
   ▼
FAISS Vector Store
   │
   ▼
Similarity Search
   │
   ▼
Llama 3.2 (Ollama)
   │
   ▼
Generated Answer
```

---

## 💬 Example

### Input

```
Question:
What is a PCB?
```

### Output

```
A Printed Circuit Board (PCB) is a board used to mechanically support and electrically connect electronic components through conductive pathways.
```

If the answer is not found:

```
I couldn't find this information in the uploaded document.
```

---

## 📦 Requirements

```text
langchain
langchain-community
langchain-huggingface
langchain-ollama
faiss-cpu
sentence-transformers
pypdf
ollama
```

Install using:

```bash
pip install -r requirements.txt
```

---

## 🔮 Future Enhancements

- ✅ Streamlit Web Interface
- ✅ Multiple PDF Upload Support
- ✅ Chat History
- ✅ Source Page Citation
- ✅ Better Retrieval using Reranking
- ✅ Support for Larger LLMs

---

## 👨‍💻 Author

**Mahewish Sayyed**

Pre-Final Year B.Tech Student  
Java | AI/ML | Web Development | RAG | LangChain

GitHub: https://github.com/mahewishsayyed

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

---

## 📄 License

This project is licensed under the MIT License.
