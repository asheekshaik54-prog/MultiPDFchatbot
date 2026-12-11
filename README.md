# 📚 Multi-PDF Chatbot using RAG and Google Gemini

An AI-powered document question-answering system that uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from multiple PDF documents and generate context-aware answers using Google's Gemini LLM.

## 🚀 Project Overview

The Multi-PDF Chatbot allows users to interact with multiple PDF documents through natural language questions.

Instead of manually searching through lengthy documents, users can ask questions and receive answers based on the retrieved document content.

The project combines document processing, text chunking, vector embeddings, semantic search, and Large Language Models to create a document-based conversational question-answering workflow.

## ✨ Key Features

- **Multiple PDF Processing:** Extract text from multiple PDF documents.
- **Text Chunking:** Divide extracted text into smaller chunks for processing.
- **Vector Embeddings:** Convert text chunks into numerical representations using Google's embedding models.
- **FAISS Vector Database:** Store and retrieve document embeddings efficiently.
- **Semantic Search:** Retrieve relevant document sections based on user questions.
- **Gemini AI Integration:** Generate context-aware answers using Google Gemini.
- **Context-Based Responses:** Instruct the LLM to answer using retrieved document context.
- **Persistent Vector Storage:** Save the FAISS index in Google Drive for reuse.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| PyPDF2 | PDF text extraction |
| LangChain | LLM application framework |
| Google Gemini | AI-powered answer generation |
| Google Embeddings | Text embedding generation |
| FAISS | Vector similarity search |
| Google Drive | Document and vector index storage |

## 🏗️ System Architecture

The project follows a Retrieval-Augmented Generation (RAG) workflow.

1. **PDF Upload:** Provide multiple PDF documents.
2. **Text Extraction:** Extract text from the PDF files using PyPDF2.
3. **Text Chunking:** Split the extracted text into smaller chunks.
4. **Embedding Generation:** Generate vector embeddings for the text chunks.
5. **Vector Storage:** Store embeddings in a FAISS vector database.
6. **Question Processing:** Accept a natural language question from the user.
7. **Similarity Search:** Retrieve the most relevant document chunks.
8. **AI Response Generation:** Pass the retrieved context and question to Gemini.
9. **Answer Generation:** Generate an answer based on the provided document context.

## 📂 Project Structure

```text
MultiPDFChatbot/
│
├── MultiPDFChatbot.ipynb
├── README.md
└── requirements.txt
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/asheekshaik54-prog/MultiPDFChatbot.git
```

### 2. Install dependencies

```bash
pip install PyPDF2 langchain langchain-google-genai google-generativeai faiss-cpu langchain-text-splitters langchain-community
```

### 3. Configure Google Gemini API

Obtain a Google Gemini API key and configure it securely in your environment.

```python
import os

os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"
```

Never upload your actual API key to GitHub.

### 4. Open the notebook

Open `MultiPDFChatbot.ipynb` using Google Colab.

### 5. Connect Google Drive

Mount Google Drive to access your PDF documents and store the FAISS vector index.

### 6. Run the notebook

Execute the notebook cells to process PDF documents, generate embeddings, create the vector index, and perform document-based question answering.

## 🧠 How RAG Works

Retrieval-Augmented Generation combines information retrieval with generative AI.

Rather than relying entirely on the LLM's pre-trained knowledge, the system retrieves relevant information from the supplied documents and uses that information as context for generating answers.

**RAG Workflow:**

```text
PDF Documents
      |
      v
Text Extraction
      |
      v
Text Chunking
      |
      v
Embedding Generation
      |
      v
FAISS Vector Database
      |
      v
User Question
      |
      v
Similarity Search
      |
      v
Relevant Context
      |
      v
Google Gemini LLM
      |
      v
Generated Answer
```

## 🎯 Learning Outcomes

Through this project, I explored:

- Retrieval-Augmented Generation (RAG).
- Large Language Model integration.
- Vector embeddings and semantic search.
- FAISS vector databases.
- Document processing using Python.
- LangChain-based AI application development.
- Prompt engineering and context-based response generation.

## 🔮 Future Improvements

- Develop a professional web-based chatbot interface.
- Support PDF uploads through the application.
- Add conversation history and memory.
- Improve document retrieval and chunking strategies.
- Add source citations and page references.
- Support additional document formats.
- Implement multi-user document management.

## 👨‍💻 Developer

**Asheek Shaik**

GitHub: [@asheekshaik54-prog](https://github.com/asheekshaik54-prog)

LinkedIn: [Connect with me](https://www.linkedin.com/in/shaik-asheek-b01152351/)

---

⭐ If you find this project interesting, consider giving the repository a star!

*Built as a hands-on project to explore Generative AI, LLMs, and Retrieval-Augmented Generation.*
