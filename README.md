# 🧠 AskMyPDF

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/RAG-LangChain-1C3C3C)
![Mistral AI](https://img.shields.io/badge/LLM-Mistral_AI-FA520F)
![Tests](https://img.shields.io/badge/tests-21_passing-2EA44F)

**Upload a PDF, ask questions, and get answers based on what the document says.**

AskMyPDF is a Retrieval-Augmented Generation (RAG) chatbot. It handles normal text PDFs as well as scanned ones, using OCR when a PDF has no readable text.

[Numbers](#-by-the-numbers) · [How it works](#-how-it-works) · [Design decisions](#-design-decisions) · [Getting started](#-getting-started) · [Limitations](#-limitations)

## 📸 Screenshots

**Ask questions and follow-ups about your PDF**

![Chat answering two questions about a machine learning PDF](docs/images/chat.png)

**Upload screen**

![AskMyPDF upload screen](docs/images/upload.png)

<sub>Demo recorded with a sample PDF and the `ministral-8b-latest` model.</sub>

## 📊 By the numbers

| Metric | Value |
|---|---|
| Application code | **~1,300 lines** across **8 modules** |
| Unit tests | **21**, all passing |
| PDF capacity | **500 chunks**, about **165 dense pages** (3,000 characters each) |
| Context per question | Top **5 chunks**, up to **7,500 characters** |
| Conversation memory | Last **10 exchanges** |
| Mistral chat calls | **1** for the first question, **2** for each follow-up |

**Local speed** (measured on an Apple M5):

| Step | Input | Median time |
|---|---|---|
| Clean and chunk text | 100 pages → 300 chunks | **3.4 ms** |
| FAISS top-5 search | 500 vectors, 1,024 dimensions | **0.03 ms** |

These were measured with synthetic text and random vectors. They leave out PDF reading, OCR and Mistral API calls, which take up most of the real response time. Answer accuracy has not been benchmarked yet.

## ✨ Features

- 📄 **Text and scanned PDFs:** detects the PDF type and runs Tesseract OCR when needed
- 🎯 **Grounded answers:** the model is told to answer only from the document, and to say so when the answer isn't there
- 💬 **Follow-up questions:** uses the conversation so far to understand questions like "explain that again"
- 🎨 **Adaptive replies:** picks up tone and style from your question (casual, academic, bulleted, detailed)
- 💾 **Chat history:** reload, delete, or download chats as JSON during a session
- 🧹 **Automatic cleanup:** uploaded PDFs are removed after processing, and chats older than 3 days are cleared when the app is used

## 🔄 How it works

```mermaid
flowchart LR
    A[Upload PDF] --> B{Has readable text?}
    B -->|Yes| C[PyPDF]
    B -->|No| D[Tesseract OCR]
    C --> E[Clean and chunk text]
    D --> E
    E --> F[Mistral embeddings]
    F --> G[(FAISS index)]
    Q[Your question] --> H[Rewrite using chat history]
    H --> I[Find top 5 chunks]
    G --> I
    I --> J[Mistral LLM]
    J --> K[Answer]
```

## 🧩 Design decisions

| Decision | Why |
|---|---|
| OCR only when a PDF has under 15 readable characters | OCR is slow, so text PDFs skip it |
| 1,500-character chunks with 200 overlap | Keeps enough context, and avoids losing sentences at chunk edges |
| Rewrite follow-up questions before searching | "Explain that again" finds nothing useful by itself |
| Temperature of 0.2 | Keeps answers close to the document |
| Limit of 500 chunks | Keeps embedding cost and time under control |
| FAISS in memory | Needs no database server and suits one PDF per session |

## 🛠️ Tech stack

| Part | Tool |
|---|---|
| UI | Streamlit |
| LLM | Mistral AI (`mistral-small-latest`) |
| Embeddings | `mistral-embed` |
| RAG pipeline | LangChain (LCEL) |
| Vector store | FAISS, in memory |
| PDF text | PyPDF |
| OCR | Tesseract, pdf2image, Poppler |

## 🚀 Getting started

### 1. Prerequisites

- Python 3.12+
- A [Mistral AI API key](https://console.mistral.ai/)
- Tesseract and Poppler, needed only for scanned PDFs:

| OS | Install |
|---|---|
| macOS | `brew install tesseract poppler` |
| Ubuntu / Debian | `sudo apt install tesseract-ocr poppler-utils` |
| Windows | [Tesseract](https://github.com/UB-Mannheim/tesseract/wiki) and [Poppler](https://github.com/oschwartz10612/poppler-windows/releases) (extract to `C:\poppler`) |

### 2. Install

```bash
git clone https://github.com/vivekpatil111/Askmy-PDF.git
cd Askmy-PDF

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

### 3. Add your API key

Create a `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key
```

### 4. Run

```bash
streamlit run app/main.py
```

Then open <http://localhost:8501>.

## ⚙️ Configuration

Optional settings for `.env`:

| Variable | Default | Purpose |
|---|---|---|
| `MISTRAL_MODEL` | `mistral-small-latest` | Chat model |
| `CHUNK_SIZE` | `1500` | Characters per chunk |
| `CHUNK_OVERLAP` | `200` | Overlap between chunks |
| `RETRIEVAL_K` | `5` | Chunks retrieved per question |
| `MAX_CHUNKS_PER_PDF` | `500` | Chunk limit; text past it is not indexed |
| `LLM_TEMPERATURE` | `0.2` | Answer randomness |
| `OCR_DPI` | `300` | Scan resolution for OCR |
| `CHAT_EXPIRATION_DAYS` | `3` | Age at which chats are cleared |

See [`app/config.py`](app/config.py) for the rest.

## 📁 Project structure

```text
├── app/
│   ├── main.py              # Streamlit app (start here)
│   ├── config.py            # Settings
│   ├── core/
│   │   ├── ocr_processor.py # PDF reading and OCR
│   │   ├── rag_pipeline.py  # Chunking, embeddings, retrieval, answers
│   │   └── text_utils.py    # Text cleaning, tone detection
│   └── utils/               # Chat storage, cleanup, sessions
├── tests/                   # Unit tests
├── Backend pipeline/        # Early pipeline experiment
├── AskMyPDF.py              # Version 1 (legacy, needs older packages)
└── askmypdf_v2.py           # Version 2 (legacy, needs older packages)
```

## 🧪 Tests

```bash
pip install pytest
MISTRAL_API_KEY=dummy-key-for-tests python -m pytest tests
```

## 🔐 Privacy

- OCR, the FAISS index, and saved chats stay on your machine.
- **Text from your PDF and your questions are sent to the Mistral AI API** for embeddings and answers, so avoid documents you aren't allowed to share with it.

## ⚠️ Limitations

- One PDF at a time; password-protected PDFs aren't supported
- Only the first 500 chunks are indexed, so the end of a very long PDF may be missed
- A PDF that mixes text and scanned pages is treated as text, so its scanned pages are skipped
- OCR is set to English
- The index is in memory, so upload the PDF again after a restart

## 👤 Author

Created by Vivek Patil: [GitHub](https://github.com/vivekpatil111)
