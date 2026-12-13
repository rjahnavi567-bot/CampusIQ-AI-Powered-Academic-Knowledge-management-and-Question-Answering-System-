# 🎓 CampusIQ
### AI-Powered Academic Knowledge Management and Question-Answering System

> An AI-powered academic intelligence platform that uses Retrieval-Augmented Generation (RAG), semantic search, document processing, and multimodal AI techniques to help users retrieve information from uploaded academic resources.

---

## 📖 Project Overview

**CampusIQ** is an AI-powered academic knowledge management and question-answering platform designed to make information retrieval from academic documents faster and more context-aware.

Students, faculty members, and researchers often work with large collections of textbooks, lecture notes, presentations, and other educational resources. Manually searching through these documents can be time-consuming.

General-purpose AI assistants may also generate responses that are unrelated to a user's prescribed academic materials.

CampusIQ addresses this problem through a **Retrieval-Augmented Generation (RAG)** architecture. Users upload academic documents, select relevant resources, and ask questions in natural language.

The system processes document content, generates semantic embeddings, retrieves relevant information, reranks candidate results, and uses a Large Language Model through the Groq API to generate answers based on the retrieved context.

The application also provides source references and confidence scores to help users understand and evaluate generated responses.

**Formal Project Title:** AetherMind: A Context-Aware Academic Intelligence Platform  
**Application Name:** CampusIQ

---

## ✨ Key Features

- 📄 Upload academic documents in PDF, DOCX, PPTX, TXT, PNG, JPG, and JPEG formats.
- 📦 Support document uploads up to 50 MB per file.
- 🤖 AI-powered academic question answering using RAG.
- 🔍 Hybrid semantic retrieval and Cross-Encoder reranking.
- 🧠 Text embedding generation using BAAI/bge-small-en-v1.5.
- 🖼️ Image embedding generation using CLIP ViT-B/32.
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

**Document Processing Pipeline**

1. User uploads an academic document.
2. Backend validates the file.
3. Text and visual content are extracted.
4. OCR is applied where required.
5. Extracted text is divided into semantic chunks.
6. Text and image embeddings are generated.
7. Structured information and vector representations are stored.
8. Processed documents become available for retrieval.

**Question-Answering Pipeline**

1. User enters a natural-language question.
2. User selects one or more academic documents.
3. The query is converted into an embedding.
4. Relevant document chunks are retrieved.
5. Candidate results are reranked using a Cross-Encoder.
6. Retrieved content is supplied as context to the LLM.
7. Groq API generates a natural-language response.
8. The application displays the answer, source reference, and confidence score.

### Architecture Diagram

**Figure: End-to-End Architecture.png**

Description: Illustrates the complete CampusIQ architecture, including document upload, processing, embedding generation, retrieval, reranking, and AI answer generation.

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
| Vector Storage | ChromaDB |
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

The repository maintains separate frontend and backend application directories.

```text
CampusIQ-AI-Powered-Academic-Knowledge-management-and-Question-Answering-System-/
│
├── backend/
│   └── Backend application, APIs, processing and AI modules
│
├── frontend/
│   └── React frontend application
│
├── Screenshots/
│   └── Application screenshots and architecture figures
│
├── testing/
│   └── Testing resources
│
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

Note: This is a high-level overview. Refer to the actual folders for the complete implementation structure.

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

Example:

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

Open another terminal:

```bash
cd frontend
npm run dev
```

Open the local frontend address displayed by Vite in the terminal.

**Note:** These commands reflect the existing README's backend entry point and the Vite-based frontend setup. Confirm the actual entry point, frontend scripts, and configuration in the repository before publishing installation instructions as final.

---

## 🔍 Retrieval Pipeline

CampusIQ combines document processing, embedding generation, semantic retrieval, and reranking.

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
| Vector Search | ChromaDB |
| Reranking | Cross-Encoder |
| Answer Generation | Groq API |

### Retrieval-Augmented Generation

The general answer-generation process is:

\[
Answer = LLM(Query, RetrievedContext)
\]

The retrieved context is obtained from the selected academic documents and supplied to the language model.

This architecture is intended to improve context relevance and reduce unsupported answers. However, retrieval errors and LLM hallucinations may still occur.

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

These figures describe document-processing results. They should not be interpreted as retrieval-accuracy percentages or guaranteed answer-quality measurements.

---

## 📸 Application Screenshots

The following screenshots demonstrate the main application interfaces and workflows.

### 1. Dashboard

Description: The central homepage showing navigation, document statistics, and an overview of application modules.

Screenshot: `Dashboard.png`

### 2. Document Upload

Description: Demonstrates the successful upload and renaming of an academic PDF before processing.

Screenshot: `PDF file successfully uploaded and saved with new title.png`

### 3. Uploaded Documents

Description: Displays uploaded academic resources with subject information, processing status, and document-management options.

Screenshot: `Uploaded_documents_page.png`

### 4. Document Management Page

Description: Shows uploaded documents and their metadata, including available actions such as viewing and deleting documents.

Screenshot: `Documents Page – A page with all uploaded files.png`

### 5. Document Viewer

Description: Demonstrates opening and reading an uploaded academic document within the application.

Screenshot: `View Page result – A uploaded file opened after clicking view button.png`

### 6. AI Question Answering

Description: Shows how users submit academic questions and receive AI-generated answers based on retrieved academic content.

Screenshot: `Ask Page – Question & Answering Page.png`

### 7. Modern Ask Interface

Description: Demonstrates the redesigned question-answering interface and context-aware AI responses.

Screenshot: `Ask_page.png`

### 8. Question History

Description: Displays previously submitted questions and their generated answers.

Screenshot: `Question History Page – A Page containing all asked questions with answers.png`

Note: Chat history is currently shared across users. Individual user-specific conversation histories are a planned enhancement.

### 9. Statistics Dashboard

Description: Presents document-processing metrics, including documents, chunks, embeddings, and extracted images.

Screenshot: `Statistics.png`

### 10. Extracted Images

Description: Shows images extracted from uploaded academic textbooks and other learning materials.

Screenshot: `Extracted images of uploaded file.png`


## 📸 Screenshots

### 1. Dashboard
Displays the main application interface and navigation.
Screenshot: `Screenshots/dashboard/dashboard.png`

### 2. Document Upload
Shows the academic document upload interface.
Screenshot: `Screenshots/document-management/document-upload.png`

### 3. AI Question Answering
Demonstrates question submission and AI-generated responses.
Screenshot: `Screenshots/question-answering/ask-interface.png`

### 4. Admin Dashboard
Shows administrative statistics and document management.
Screenshot: `Screenshots/admin-dashboard/admin-dashboard.png`


---

## 📈 Architecture and Performance Figures

The repository includes supporting figures for understanding the architecture and document-processing results.

| Figure | Description |
|---|---|
| `End-to-End Architecture.png` | Complete document-processing and RAG workflow |
| `Logical Database Design and Architecture.png` | Logical relationship between application storage components |
| `Average Processing Metrics per Document.png` | Average pages, chunks, embeddings, and images per document |
| `Bar_Graph_of_Chunking Performance Analysis.png` | Semantic chunking analysis |
| `Pie_chart_Document Upload Status.png` | Document upload status distribution |
| `Documents Table Data.png` | Example document table data |
| `document_images Table Data.png` | Example extracted-image table data |

---

## 🗄️ Database Overview

CampusIQ uses PostgreSQL for structured application data and ChromaDB for vector-based retrieval.

### PostgreSQL

The relational database stores structured information, including:

- User records.
- Uploaded document metadata.
- Extracted text chunks.
- Document image information.
- Other application-related records.

### ChromaDB

ChromaDB stores vector representations used by the semantic retrieval workflow.

### Logical Database Architecture

**Figure: Logical Database Design and Architecture.png**

Description: Illustrates the logical relationship between structured application records, document content, image information, and vector storage.

---

## 🔐 Security

The application includes the following security-related features:

- Password hashing.
- JWT-based authentication.
- Protected API endpoints.
- Environment-variable-based API credential storage.

Users should configure their own database credentials and Groq API key when running the application locally.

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
