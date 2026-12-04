# Campus-Knowledge-Assistant
# 🎓 Campus Knowledge Assistant – RAG Chatbot

## 📌 Description
Campus Knowledge Assistant is an AI-powered PDF Question Answering Chatbot built using Streamlit, LangChain, Groq LLM, Hugging Face Embeddings, and ChromaDB.

It allows users to upload PDF documents and ask questions based on their content. The chatbot retrieves relevant information from the uploaded documents and generates accurate, context-based answers using a Large Language Model (LLM).

## 🚀 Features
- 📄 Upload and process PDF documents.
- 🤖 AI-powered question-answering system.
- 🔍 Semantic search using vector embeddings.
- 🧠 Retrieval-Augmented Generation (RAG) architecture.
- 💬 Interactive chat interface using Streamlit.
- 📚 Displays relevant PDF page sources.
- 🏆 Shows top 3 retrieved passages.
- 🔑 Secure Groq API key input.
- ⚙️ Adjustable LLM temperature.
- 🗑️ Clear chat history option.
- 🎨 Professional dark-themed UI.

## 🛠️ Technologies Used
- Python
- Streamlit
- LangChain
- Groq LLM (GPT-OSS 20B)
- Hugging Face Embeddings
- ChromaDB
- PyPDF
- Recursive Character Text Splitter
- Python-dotenv

## ⚙️ How It Works
1. Upload a PDF document.
2. Extract text from the PDF.
3. Split the text into smaller chunks.
4. Generate embeddings using Hugging Face.
5. Store embeddings in ChromaDB.
6. Retrieve the most relevant passages based on the user's question.
7. Send the retrieved context to the Groq LLM.
8. Generate and display the final answer.

## 📂 Project Structure

```text
Campus-Knowledge-Assistant/
│
├── main.py
├── information.pdf
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Campus-Knowledge-Assistant.git
```

### 2. Open Project Folder

```bash
cd Campus-Knowledge-Assistant
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

Create a `.env` file in the project folder:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from:
https://console.groq.com/keys

### 5. Run the Application

```bash
streamlit run main.py
```

## 📄 Requirements

The project requires the following Python libraries:

- streamlit
- python-dotenv
- langchain-groq
- langchain-community
- langchain-text-splitters
- langchain-huggingface
- langchain-chroma
- sentence-transformers
- chromadb
- pypdf

## 🎯 Use Cases
- College information assistance.
- Admission-related queries.
- Fee structure information.
- Hostel and campus facility queries.
- Question answering from academic PDFs.
- Document-based AI assistance.

## 🔮 Future Improvements
- Support for multiple PDF documents.
- Chat history download.
- Improved document management.
- User authentication.
- More advanced source citations.

## 👨‍💻 Author
Developed as an AI/ML and Generative AI project.

## ⭐ Support
If you find this project useful, don't forget to give it a star!
