# 🎬 StreamNote AI — Automated Video Summarization, Extraction & RAG Q&A

**StreamNote AI** is an end-to-end **Retrieval-Augmented Generation (RAG)** and **Video Intelligence** application that transforms YouTube streams and local video/audio files into structured notes, concise summaries, actionable takeaways, and an interactive Q&A knowledge base.

---

## 📌 Problem Statement & Solution

### The Problem
Students, developers, researchers, and professionals spend hours watching long YouTube tutorials, lectures, podcasts, and local video recordings just to extract key concepts or locate a specific answer. Key challenges include:
- **Information Overload:** Manually scrubbing through 1–2 hour videos to find a single explanation or takeaway is slow and frustrating.
- **Unstructured Content:** Raw video transcripts are walls of text—key takeaways, action items, decisions, and open questions remain buried.
- **Multilingual Barriers:** Many educational and tech videos are recorded in **Hinglish** (Hindi + English code-switching), which standard English-only speech-to-text tools struggle to transcribe accurately.

### How StreamNote AI Solves It
StreamNote AI automates the entire **Audio → Transcription → Structured Notes → RAG Q&A** workflow:
1. **Universal Media Ingestion:** Accepts either a YouTube URL (`yt-dlp`) or any local audio/video file (`pydub` + FFmpeg), normalizes it to 16 kHz mono WAV, and splits it into 10-minute chunks for reliable processing.
2. **Dual-Engine Speech-to-Text:**
   - **English:** Transcribed locally using **OpenAI Whisper** (`small` by default) for privacy and zero per-minute transcription cost.
   - **Hinglish:** Routed to **Sarvam AI** (`saaras:v2.5`), automatically slicing audio into 25-second segments to comply with API limits while translating Hinglish speech into clean English text.
3. **Structured Intelligence Extraction:** Uses **Mistral AI** (`mistral-small-latest`) orchestrated via **LangChain LCEL** to generate a concise title, a Map-Reduce bulleted summary, and dedicated lists of **Action Items** (with owners & deadlines), **Key Decisions**, and **Open Questions**.
4. **Grounded RAG Chat:** Splits the transcript into overlapping chunks, embeds them locally with **HuggingFace (`all-MiniLM-L6-v2`)**, stores them in **ChromaDB**, and answers user questions strictly from the retrieved transcript context to prevent hallucinations.

---

## ✨ Key Features

- **YouTube & Local File Support:** Paste any YouTube link or local `.mp4`, `.mp3`, `.wav`, `.mkv`, etc.
- **English & Hinglish Support:** Seamless switching between local Whisper and Sarvam AI Speech-to-Text-Translate.
- **Map-Reduce Summarization:** Handles long transcripts cleanly without exceeding LLM context limits.
- **Automated Key Takeaways:** Extracts Action Items, Key Decisions, and Unresolved Questions from the video.
- **Interactive RAG Q&A:** Chat with your video notes and transcript using context-grounded responses.
- **Dual Interface:** Modern dark-themed **Streamlit Web UI** (`app.py`) with live pipeline status, plus a lightweight **CLI** (`main.py`).

---

## 🖥️ UI Preview

![StreamNote AI Web UI](assets/ui-preview.png)

---

## 🛠️ Tech Stack

| Category | Technologies Used |
| :--- | :--- |
| **Language** | Python 3.10+ |
| **Web UI** | Streamlit (with custom dark-theme CSS) |
| **Speech-to-Text (English)** | OpenAI Whisper (local), PyTorch, Torchaudio |
| **Speech-to-Text (Hinglish)** | Sarvam AI REST API (`saaras:v2.5`) |
| **Media & Audio Processing** | `yt-dlp`, `pydub`, `static-ffmpeg`, `ffmpeg-python` |
| **LLM & Orchestration** | LangChain (`langchain-core`, `langchain-community`, `langchain-text-splitters`), Mistral AI (`langchain-mistralai`, `mistral-small-latest`) |
| **Vector Database & Embeddings** | ChromaDB (local persistent store), HuggingFace `sentence-transformers` (`all-MiniLM-L6-v2`) |
| **Configuration & Utilities** | `python-dotenv`, `requests`, `tiktoken`, `audioop-lts` |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Input: YouTube URL or Local Video/Audio"] --> B["utils/audio_processor.py<br/>yt-dlp / pydub + FFmpeg<br/>16kHz Mono WAV & 10-min Chunks"]
    B --> C{"Language Mode?"}

    C -- "English" --> D1["core/transcriber.py<br/>Local OpenAI Whisper"]
    C -- "Hinglish" --> D2["core/transcriber.py<br/>25s Slices → Sarvam AI (saaras:v2.5)<br/>Speech-to-Text + Translate"]

    D1 --> E["Unified English Transcript"]
    D2 --> E

    E --> F["core/summarize.py<br/>Mistral AI (LCEL)<br/>Title + Map-Reduce Summary"]
    E --> G["core/extractor.py<br/>Mistral AI (LCEL)<br/>Action Items, Decisions, Questions"]
    E --> H["core/vector_store.py<br/>Text Splitter (500/50) + all-MiniLM-L6-v2<br/>Persist to ChromaDB (vector_db/)"]

    H --> I["core/rag_engine.py<br/>Similarity Retriever (k=4) + Mistral AI"]
    J["User Question"] --> I
    I --> K["Grounded Answer"]

    F --> L["Streamlit Web UI (app.py) / CLI (main.py)"]
    G --> L
    K --> L
```

### How It Works (Step-by-Step)
1. **Audio Acquisition (`utils/audio_processor.py`):** Downloads audio from YouTube or converts a local media file into a 16 kHz mono WAV file, then segments it into 10-minute chunks saved under `downloades/`.
2. **Transcription (`core/transcriber.py`):**
   - For `english`, loads Whisper locally and transcribes each chunk.
   - For `hinglish`, further slices each chunk into 25-second pieces and calls Sarvam AI's `speech-to-text-translate` endpoint.
3. **Title & Summarization (`core/summarize.py`):** Generates a ≤8-word title from the opening transcript and runs a Map-Reduce summarization chain over 3,000-character chunks.
4. **Structured Extraction (`core/extractor.py`):** Runs three specialized LangChain LCEL chains to extract Action Items, Key Decisions, and Open Questions.
5. **Vector Indexing & RAG (`core/vector_store.py`, `core/rag_engine.py`):** Splits the transcript into 500-character chunks (50-character overlap), embeds them using `all-MiniLM-L6-v2`, and stores them in `vector_db/`. User queries retrieve the top 4 relevant chunks and pass them to `mistral-small-latest` to generate grounded answers.

---

## 📁 File Structure

```text
Ai_Video_Assisstance_Using_RAG/
├── app.py                     # Streamlit web UI with live pipeline status & RAG chat
├── main.py                    # Interactive CLI entry point for running the pipeline
├── requirements.txt           # Python dependencies
├── .env.example               # Environment variable template
├── README.md                  # Project documentation
├── assets/
│   └── ui-preview.png         # Streamlit UI screenshot
├── core/                      # Core AI & RAG pipeline modules
│   ├── transcriber.py         # Dual-mode STT (Local Whisper & Sarvam AI)
│   ├── summarize.py           # Title generation & Map-Reduce summarization
│   ├── extractor.py           # Action items, key decisions, and open questions
│   ├── vector_store.py        # Text splitting, HuggingFace embeddings & ChromaDB
│   └── rag_engine.py          # LCEL RAG retrieval & Q&A chain
├── utils/
│   └── audio_processor.py     # YouTube download (yt-dlp), WAV conversion & chunking
├── downloades/                # Temporary downloaded/chunked WAV files (generated at runtime)
└── vector_db/                 # Persistent ChromaDB vector store (generated at runtime)
```

---

## 🚀 Setup & Getting Started

### 1. Prerequisites
- **Python 3.10+** (tested up to Python 3.13 with `audioop-lts`)
- **FFmpeg** (Note: `static-ffmpeg` is included in `requirements.txt` and configured automatically in `app.py` and `main.py`. Installing system FFmpeg is still recommended for best compatibility):
  - **Ubuntu/Debian:** `sudo apt update && sudo apt install ffmpeg`
  - **macOS:** `brew install ffmpeg`
  - **Windows:** Download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to `PATH`.

### 2. Clone & Create a Virtual Environment
```bash
git clone <your-repo-url>
cd Ai_Video_Assisstance_Using_RAG

python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows (PowerShell / CMD)
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the project root (do **not** commit this file to version control):

```env
# Required for Summarization, Extraction, and RAG Q&A
MISTRAL_API_KEY=your_mistral_api_key_here

# Required only if using the "hinglish" language option
SARVAM_API_KEY=your_sarvam_api_key_here

# Optional overrides
WHISPER_MODEL=small
SARVAM_STT_MODEL=saaras:v2.5
```

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `MISTRAL_API_KEY` | **Yes** | — | API key for Mistral AI (`mistral-small-latest`) |
| `SARVAM_API_KEY` | For Hinglish | — | Subscription key for Sarvam AI STT-Translate API |
| `WHISPER_MODEL` | No | `small` | Whisper model size (`tiny`, `base`, `small`, `medium`, `large`) |
| `SARVAM_STT_MODEL` | No | `saaras:v2.5` | Sarvam speech-to-text-translate model |

---

## ▶️ Running the Project

### Option A: Streamlit Web UI (Recommended)
```bash
streamlit run app.py
```
1. Open the local URL shown in your terminal (typically `http://localhost:8501`).
2. Paste a **YouTube URL** or a **local video/audio file path** in the sidebar.
3. Select **english** or **hinglish** and click **⚡ Analyse**.
4. Review the generated title, structured summary, transcript, action items, decisions, and open questions, then use the interactive Q&A chat to ask questions about the video.

### Option B: Command-Line Interface (CLI)
```bash
python main.py
```
Follow the prompts to enter your video source and language, view the extracted insights in the terminal, and start an interactive Q&A session (type `exit` to quit).

---

## 🔧 Troubleshooting

- **`MISTRAL_API_KEY` / `SARVAM_API_KEY` errors:** Ensure `.env` exists in the project root and contains valid keys without extra quotes or spaces.
- **Slow Whisper transcription:** By default, Whisper runs on CPU if CUDA is unavailable. Use `WHISPER_MODEL=base` or `tiny` in `.env` for faster CPU execution, or install a CUDA-enabled PyTorch build for GPU acceleration.
- **First-run model download delays:** On the first run, Whisper downloads the speech model and HuggingFace downloads `all-MiniLM-L6-v2`. Subsequent runs use the local cache.
- **Large `downloades/` or `vector_db/` folders:** Both directories store runtime artifacts and can be safely excluded via `.gitignore`.

---

## 🔮 Future Enhancements

- **PDF / TXT Export:** Add one-click export of video summaries and transcripts using `reportlab` / `fpdf2` (already listed in `requirements.txt`).
- **Timestamped Citations:** Link Q&A answers directly to the video timestamp where the topic was discussed.
- **Multi-Video History:** Persist multiple processed videos in separate ChromaDB collections for cross-video search.
