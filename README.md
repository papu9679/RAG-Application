# 📚 RAG Application — AI-Powered PDF Chatbot

An AI-powered PDF chatbot where users upload a document and ask questions about it in natural language. It uses **Retrieval-Augmented Generation (RAG)** to find the relevant parts of the uploaded PDF and generate answers grounded in that content.

🔗 **Live demo:** [rag-application-delta.vercel.app](https://rag-application-delta.vercel.app)

---

## ✨ Features

- **📄 PDF Upload:** Upload PDF documents (up to 10 MB) to build a document knowledge base.
- **✂️ Intelligent Text Chunking:** Extracts PDF content and splits it into smaller chunks for efficient retrieval.
- **🧠 Semantic Embeddings:** Generates vector embeddings using Google's Gemini Embedding API.
- **🗄️ Vector Storage:** Stores document embeddings in Pinecone for similarity-based retrieval.
- **🔍 Context-Aware Retrieval:** Retrieves the document chunks most relevant to the user's question.
- **💬 AI-Powered Conversations:** Generates answers from the retrieved content using a Gemini LLM.
- **📁 Document Management:** View and manage uploaded documents through a dedicated panel.
- **🆕 New Chat:** Start a fresh conversation without re-uploading indexed documents.
- **📱 Responsive Interface:** Clean interface that works on desktop and mobile.

## 🏗️ How It Works

### 1. Document Ingestion

- The user uploads a PDF.
- The backend extracts the text from the PDF.
- The text is split into smaller chunks.
- Each chunk is converted into a vector embedding using Gemini.

### 2. Vector Storage

- Embeddings are stored in Pinecone.
- Each vector keeps metadata, including the document information and its text chunk.

### 3. Query Processing

- The user asks a question in the chat interface.
- The question is converted into an embedding.
- Pinecone runs a similarity search and returns the most relevant chunks.

### 4. Response Generation

- The retrieved chunks are passed to the LLM as context.
- The model generates an answer based on the retrieved content.
- The answer is shown in the chat interface.

### RAG Pipeline

```text
          PDF Upload
               ↓
        PDF Text Extraction
               ↓
          Text Chunking
               ↓
       Gemini Embeddings
               ↓
       Pinecone Vector DB
               ↓
          User Query
               ↓
        Query Embedding
               ↓
       Similarity Search
               ↓
       Relevant Text Chunks
               ↓
       LLM + Retrieved Context
               ↓
        Contextual Answer
```

## 🛠️ Tech Stack

| Category         | Technologies        |
| ---------------- | ------------------- |
| Frontend         | React.js, Vite      |
| Styling          | Tailwind CSS        |
| Backend          | Node.js, Express.js |
| AI Framework     | LangChain           |
| LLM & Embeddings | Google Gemini API   |
| Vector Database  | Pinecone            |
| Database         | MongoDB             |
| Deployment       | Vercel (frontend)   |

## 📂 Project Structure

```text
RAG-Application/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── routes/
│   │   ├── middlewares/
│   │   └── utils/
│   ├── uploads/
│   └── server.js
│
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm
- Google Gemini API key
- Pinecone account, API key and index
- MongoDB connection string

### 1. Clone the Repository

```bash
git clone https://github.com/papu9679/RAG-Application.git
cd RAG-Application
```

### 2. Backend Setup

```bash
cd backend
npm install --legacy-peer-deps
```

Create a `.env` file in the `backend` directory:

```env
PORT=5000
GEMINI_CHAT_MODEL=gemini-3.5-flash-lite
GEMINI_API_KEY=your_gemini_api_key
MONGO_URI=your_mongodb_connection_string
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX=your_pinecone_index_name
```

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend` directory:

```env
VITE_BACKEND_BASE_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open the local URL shown by Vite.

## 🔐 Environment Variables

| Variable                | Description                               |
| ----------------------- | ----------------------------------------- |
| `PORT`                  | Backend server port                       |
| `GEMINI_API_KEY`        | Google Gemini API authentication          |
| `GEMINI_CHAT_MODEL`     | Gemini model used to generate answers     |
| `MONGO_URI`             | MongoDB connection string                 |
| `PINECONE_API_KEY`      | Pinecone API authentication               |
| `PINECONE_INDEX`        | Pinecone index name                       |
| `VITE_BACKEND_BASE_URL` | Backend API base URL (used by frontend)   |

## 🚀 Deployment

- **Frontend:** Vercel — [rag-application-delta.vercel.app](https://rag-application-delta.vercel.app)
- **Backend:** [add your backend host here]. Set its URL in the frontend's `VITE_BACKEND_BASE_URL`.

## 🎯 Key Learnings

- Understanding the complete Retrieval-Augmented Generation architecture.
- Implementing document ingestion and text chunking pipelines.
- Generating and managing high-dimensional vector embeddings.
- Integrating Pinecone for semantic similarity search.
- Connecting LLMs with retrieved contextual information.
- Handling large document ingestion and embedding batches.
- Building a modular full-stack application with React and Express.

## 🏛️ Architecture

![RAG application architecture diagram](Explainations.svg)

## 👤 Author

Built by **Sayan** · GitHub: [@papu9679](https://github.com/papu9679)