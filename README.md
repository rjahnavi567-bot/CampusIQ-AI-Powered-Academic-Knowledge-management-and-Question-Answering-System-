# 🎓 CampusIQ
### AI-Powered Academic Knowledge Management and Question-Answering System

> An AI-powered academic intelligence platform that combines Retrieval-Augmented Generation (RAG), semantic search, document processing, and multimodal AI to help users retrieve information from their uploaded academic resources.

---

## 📖 Project Overview

**CampusIQ** is an AI-powered academic knowledge management and question-answering platform designed to make information retrieval from academic documents faster, easier, and more context-aware.

Students, faculty members, and researchers often work with large collections of textbooks, lecture notes, presentations, and other educational resources. Manually searching through these documents can be time-consuming.

General-purpose AI assistants may also generate responses that are unrelated to a user's prescribed academic materials.

CampusIQ addresses these challenges through a **Retrieval-Augmented Generation (RAG)** architecture. Users can upload academic documents, select relevant resources, and ask questions in natural language.

The system extracts text and visual content, generates semantic embeddings, retrieves relevant information, reranks candidate results, and uses a Large Language Model through the Groq API to generate responses based on the retrieved context.

The application also provides source references and confidence scores to help users understand and evaluate generated responses.

**Formal Project Title:** AetherMind: A Context-Aware Academic Intelligence Platform  
**Application Name:** CampusIQ

---

## ✨ Key Features

- 📄 Upload academic documents in PDF, DOCX, PPTX, TXT, PNG, JPG, and JPEG formats.
- 📦 Support document uploads up to 50 MB per file.
- 🤖 AI-powered academic question answering using Retrieval-Augmented Generation (RAG).
- 🔍 Hybrid semantic retrieval and Cross-Encoder reranking.
- 🧠 Text embedding generation using BAAI/bge-small-en-v1.5.
- 🖼️ Image embedding generation using CLIP ViT-B/32.
- 🗃️ Vector storage and semantic retrieval using ChromaDB and Qdrant.
- 📚 Automatic extraction and processing of academic document content.
- 🔎 OCR support using Tesseract.
- 🧩 Document-layout and visual-region detection using DocLayout-YOLO.
- 📝 Image caption generation using Florence.
- 📖 Multiple-document selection for a single query.
- 🔗 Source document references with generated answers.
- 📊 Confidence-score display.
- 📈 Document-processing statistics and analytics dashboard.
- 🔐 JWT-based authentication and password hashing.
- 🛠️ Administrative document, user, and processing management.

---

## 🏗️ System Architecture

CampusIQ follows a modular architecture that combines frontend development, backend APIs, document processing, vector-based retrieval, and LLM-based answer generation.

### High-Level Workflow

#### Document Processing Pipeline

1. User uploads an academic document.
2. Backend validates the uploaded file.
3. Text and visual content are extracted from the document.
4. OCR is applied where required.
5. Extracted text is divided into semantic chunks.
6. Text embeddings are generated using BAAI/bge-small-en-v1.5.
7. Image embeddings are generated using CLIP ViT-B/32.
8. Structured application data and vector representations are stored in their respective databases.
9. Processed documents become available for retrieval.

#### Question-Answering Pipeline

1. User enters a natural-language question.
2. User selects one or more academic documents.
3. The query is converted into an embedding.
4. Relevant document content is retrieved using semantic search.
5. Image-related information can also be retrieved through image embeddings.
6. Candidate results are reranked using a Cross-Encoder.
7. Retrieved content is supplied as context to the LLM.
8. Groq API generates a natural-language response.
9. The application displays the answer, source reference, and confidence score.

### Architecture Diagram

**End-to-End Architecture**

![CampusIQ End-to-End Architecture](screenshots/architecture/01-end-to-end-architecture.png)

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, JavaScript, HTML5, CSS3 |
| Frontend Build Tool | Vite |
| Routing | React Router |
| API Communication | Axios |
| Backend | Python 3.11.9, FastAPI |
| ASGI Server | Uvicorn |
| ORM | SQLAlchemy |
| Relational Database | PostgreSQL |
| Text Vector Database | ChromaDB |
| Image Vector Database | Qdrant |
| LLM Integration | Groq API |
| Text Embeddings | BAAI/bge-small-en-v1.5 |
| Image Embeddings | CLIP ViT-B/32 |
| Reranking | cross-encoder/ms-marco-MiniLM-L-6-v2 |
| Image Captioning | Florence |
| Layout Detection | DocLayout-YOLO |
| OCR | Tesseract OCR |
| Image Processing | OpenCV, Pillow |
| PDF Processing | PyMuPDF |
| DOCX Processing | python-docx |
| PPTX Processing | python-pptx |
| Numerical Processing | NumPy |
| Machine Learning Utilities | scikit-learn |

---

## 📂 Project Structure

The repository maintains separate frontend and backend application directories, along with documentation screenshots and testing resources.

```text
CampusIQ-AI-Powered-Academic-Knowledge-management-and-Question-Answering-System-/
│
├── backend/
│   └── Backend application, APIs, document processing and AI modules
│
├── frontend/
│   └── React frontend application
│
├── screenshots/
│   ├── Authentication/
│   ├── analytics/
│   ├── architecture/
│   ├── dashboard/
│   ├── document-management/
│   └── question-answering/
│
├── testing/
│   └── Testing resources
│
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

**Note:** This is a high-level overview. Refer to the actual repository folders for the complete implementation structure.

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the application:

- Python 3.11 or compatible version.
- Node.js and npm.
- PostgreSQL.
- Git.
- Tesseract OCR.
- A Groq API key.

Additional document-processing and AI dependencies are installed through the project dependency files.

### 1. Clone the Repository

```bash
git clone https://github.com/rjahnavi567-bot/CampusIQ-AI-Powered-Academic-Knowledge-management-and-Question-Answering-System-.git
```

Navigate into the project directory:

```bash
cd CampusIQ-AI-Powered-Academic-Knowledge-management-and-Question-Answering-System-
```

### 2. Set Up the Python Virtual Environment

From the repository root:

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows Command Prompt:**

```cmd
venv\Scripts\activate
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Backend Dependencies

From the repository root:

```bash
pip install -r requirements.txt
```

### 5. Configure PostgreSQL

Create a PostgreSQL database for the application.

Update the database connection details in the backend environment configuration.

### 6. Configure Environment Variables

Create a `.env` file inside the backend directory.

Example configuration:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/academic_db

GROQ_API_KEY=your_groq_api_key
```

Replace the example values with your actual local database credentials and API key.

**Security note:** Never commit your actual `.env` file, database password, or API credentials to GitHub.

### 7. Install Frontend Dependencies

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

---

## ▶️ Running the Application

The frontend and backend must be started in separate terminals.

### Start the Backend

Open a terminal at the repository root, activate the Python virtual environment, and run:

```bash
cd backend
uvicorn main:app --reload
```

Backend address:

```text
http://127.0.0.1:8000
```

API documentation, when enabled by the FastAPI application:

```text
http://127.0.0.1:8000/docs
```

### Start the Frontend

Open another terminal at the repository root:

```bash
cd frontend
npm run dev
```

Open the local frontend address displayed by Vite in the terminal.

---

## 🔍 Retrieval Pipeline

CampusIQ combines document processing, embedding generation, semantic retrieval, and reranking to retrieve relevant academic information.

| Stage | Technology / Approach |
|---|---|
| PDF Extraction | PyMuPDF |
| DOCX Extraction | python-docx |
| PPTX Extraction | python-pptx |
| OCR | Tesseract |
| Layout Detection | DocLayout-YOLO |
| Image Captioning | Florence |
| Text Chunking | Semantic Paragraph Chunking |
| Text Embedding | BAAI/bge-small-en-v1.5 |
| Image Embedding | CLIP ViT-B/32 |
| Text Vector Dimension | 384 |
| Image Vector Dimension | 512 |
| Text Vector Storage and Search | ChromaDB |
| Image Vector Storage and Search | Qdrant |
| Reranking | Cross-Encoder |
| Answer Generation | Groq API |

### Vector Database Responsibilities

**ChromaDB**

ChromaDB is used to store text embeddings and support semantic retrieval of relevant academic text content.

**Qdrant**

Qdrant is used to store image embeddings generated using CLIP ViT-B/32. These vector representations support semantic search for relevant visual content extracted from academic documents.

### Retrieval-Augmented Generation

The general answer-generation process can be represented as:

$$
Answer = LLM(Query, RetrievedContext)
$$

The retrieved context is obtained from the selected academic documents and supplied to the language model.

The retrieval and reranking stages are intended to improve context relevance and reduce unsupported answers. However, retrieval errors and LLM hallucinations may still occur.

---

## 📊 Evaluation Results

The following values represent the recorded document-processing evaluation dataset.

### Document Processing Statistics

| Metric | Recorded Value |
|---|---:|
| Academic Documents | 30 |
| Total Pages | 12,883 |
| Total Words | 3,943,960 |
| Total Paragraphs | 12,517 |
| Semantic Chunks | 12,614 |
| Vector Embeddings | 18,457 |
| Extracted Images | 6,187 |

### Average Processing Metrics

| Metric | Average per Document |
|---|---:|
| Pages | 429.43 |
| Words | 131,465.33 |
| Semantic Chunks | 420.47 |
| Vector Embeddings | 615.23 |

These figures describe document-processing results from the recorded dataset. They should not be interpreted as retrieval-accuracy percentages, response-time measurements, or guaranteed answer-quality results.

---

## 📸 Application Screenshots

This section showcases the CampusIQ web application's user interface, document management capabilities, AI-powered question-answering workflow, processing analytics, and system architecture.

### 1. Authentication

Demonstrates the authentication interfaces used to access the CampusIQ platform.

| Screenshot | Description |
|---|---|
| [01-registration.png](screenshots/Authentication/01-registration.png) | Displays the user registration interface for creating a new CampusIQ account. |
| [02-login.png](screenshots/Authentication/02-login.png) | Shows the login interface for authenticated access to the application. |

### 2. Dashboard

Showcases the main dashboard and the primary interfaces through which users interact with CampusIQ.

| Screenshot | Description |
|---|---|
| [01-dashboard.png](screenshots/dashboard/01-dashboard.png) | Displays the main dashboard and provides an overview of the application's features. |
| [02-upload-interface.png](screenshots/dashboard/02-upload-interface.png) | Shows the interface used to upload academic documents to the platform. |
| [03-ask-interface.png](screenshots/dashboard/03-ask-interface.png) | Demonstrates the interface where users submit questions about their uploaded academic materials. |
| [04-uploaded-documents-interface.png](screenshots/dashboard/04-uploaded-documents-interface.png) | Displays the interface for accessing and managing uploaded documents. |
| [05-history-interface.png](screenshots/dashboard/05-history-interface.png) | Shows the question history interface containing previously submitted questions and generated answers. |

### 3. Document Management

Demonstrates the document upload, storage, and viewing functionalities.

| Screenshot | Description |
|---|---|
| [01-document-upload.png](screenshots/document-management/01-document-upload.png) | Illustrates the document upload process for supported academic file formats. |
| [02-uploaded-documents.png](screenshots/document-management/02-uploaded-documents.png) | Displays the list of uploaded documents available for document-based question answering. |
| [03-document-viewer.png](screenshots/document-management/03-document-viewer.png) | Shows the document viewing interface for accessing an uploaded academic file. |

### 4. AI-Powered Question Answering

Highlights the Retrieval-Augmented Generation (RAG) workflow, generated responses, and source references.

| Screenshot | Description |
|---|---|
| [01-ask-interface.png](screenshots/question-answering/01-ask-interface.png) | Shows the question submission interface for querying selected academic documents. |
| [02-generated-answer.png](screenshots/question-answering/02-generated-answer.png) | Demonstrates an AI-generated response based on retrieved academic document content. |
| [03-source-reference.png](screenshots/question-answering/03-source-reference.png) | Illustrates the source reference provided alongside an answer to help users identify supporting document content. |
| [04-question-history.png](screenshots/question-answering/04-question-history.png) | Displays previously submitted questions and their corresponding answers. |

### 5. Analytics and Processing Metrics

Presents document-processing information, extracted visual content, and evaluation-related statistics.

| Screenshot | Description |
|---|---|
| [01-uploaded-documents-in-folder.png](screenshots/analytics/01-uploaded-documents-in-folder.png) | Shows the folder structure used to store uploaded academic documents. |
| [02-extracted-images.png](screenshots/analytics/02-extracted-images.png) | Demonstrates images and visual elements extracted from uploaded academic documents. |
| [Statistics.png](screenshots/analytics/Statistics.png) | Displays application statistics and document-processing information. |
| [Average Processing Metrics per Document](screenshots/analytics/stat-Average%20Processing%20Metrics%20per%20Document.png) | Presents average document-processing metrics, including pages, words, chunks, and embeddings. |
| [Chunking Performance Analysis](screenshots/analytics/stat-Bar_Graph_of_Chunking%20Performance%20Analysis.png) | Visualizes the chunking performance analysis across the processed academic documents. |
| [Document Upload Status](screenshots/analytics/stat-Pie_chart_Document%20Upload%20Status.png) | Illustrates the distribution of successful and unsuccessful document upload attempts. |

### 6. System Architecture

Illustrates the high-level application architecture and logical database design.

| Diagram | Description |
|---|---|
| [01-end-to-end-architecture.png](screenshots/architecture/01-end-to-end-architecture.png) | Presents the end-to-end CampusIQ workflow, covering document upload, processing, retrieval, and AI-generated responses. |
| [02-logical-database-architecture.png](screenshots/architecture/02-logical-database-architecture.png) | Illustrates the logical database architecture and relationships between the application's data entities. |

---

## 🗄️ Database Overview

CampusIQ uses PostgreSQL, ChromaDB, and Qdrant to manage structured application data and vector representations.

### PostgreSQL — Relational Database

PostgreSQL stores structured application information, including:

- User records.
- Uploaded document metadata.
- Extracted text chunks.
- Document image information.
- Other application-related records.

SQLAlchemy is used as the Object Relational Mapper (ORM) for database interaction.

### ChromaDB — Text Vector Storage

ChromaDB stores text embeddings generated using BAAI/bge-small-en-v1.5.

These vector representations support semantic search and retrieval of relevant academic text chunks based on user queries.

### Qdrant — Image Vector Storage

Qdrant stores image embeddings generated using CLIP ViT-B/32.

These image vectors support semantic search for relevant visual content extracted from academic documents.

### Logical Database Architecture

![CampusIQ Logical Database Architecture](screenshots/architecture/02-logical-database-architecture.png)

---

## 🔐 Security

The application includes the following security-related features:

- Password hashing.
- JWT-based authentication.
- Protected API endpoints.
- Environment-variable-based API credential storage.

Users should configure their own database credentials and Groq API key when running the application locally.

Sensitive configuration files, passwords, and API credentials should not be committed to the repository.

---

## ⚠️ Current Limitations

Some areas require further improvement:

- Processing large academic PDFs can be time-consuming.
- Image extraction may produce incorrect visual regions.
- Semantic retrieval may return irrelevant results for some queries.
- RAG grounding does not completely eliminate unsupported responses.
- Mathematical equation extraction needs improvement.
- Local CPU and memory constraints affect processing performance.
- Chat history is currently shared rather than user-specific.
- Individual chat-history PDF export is not available.
- The application has not yet been deployed to production.

---

## 🚀 Future Enhancements

Planned improvements include:

- Improved retrieval relevance and answer grounding.
- Advanced mathematical equation extraction.
- More accurate image and diagram extraction.
- Student-specific chat history.
- Individual chat-history PDF export.
- Improved frontend responsiveness and accessibility.
- Performance optimization for large documents.
- Audio and video lecture indexing.
- Multi-language academic support.
- Production deployment and scalable infrastructure.
- More comprehensive retrieval and answer-quality evaluation.

---

## 👩‍💻 Developer

**Reddy Jahnavi**

B.Tech – Computer Science and Engineering

### Internship Details

**Organization:** GVP College of Engineering  
**Internship Title:** Full Stack Development & Database Management Intern  
**Period:** May 2026 – July 2026  
**Duration:** 2 Months

**Project Development:** Individually developed as part of the internship, with mentor guidance and feedback.

### Project Goal

To make academic information retrieval more accessible through context-aware AI, semantic search, and document-based question answering.

---

## 📄 License

This project is distributed under the license included in the repository.

Refer to the [`LICENSE`](LICENSE) file for the applicable terms.

---

## ⭐ Acknowledgement

This project was developed as an individual internship project under the Full Stack Development & Database Management Intern program at GVP College of Engineering.

I thank my internship mentor for guidance and feedback throughout the project development process.
