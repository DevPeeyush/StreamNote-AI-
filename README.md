# AI Video Assistant (RAG)

A lightweight pipeline that downloads/transcribes videos, summarizes content, extracts action items and decisions, and builds a RAG (Retrieval-Augmented Generation) chain for Q&A.

**Contents**
- Tech stack used
- APIs used (no API keys included)
- Folder / file structure
- How to execute on your system
- Workflow (Input → Output)

---

**Tech Stack**
- **Language:** Python 3.10+
- **Web UI:** Streamlit
- **Speech-to-Text:** OpenAI Whisper (local)
- **Deep Learning backend:** PyTorch / Torchaudio
- **Video download & audio processing:** yt-dlp, pydub, FFmpeg
- **RAG & orchestration:** LangChain, langchain-mistralai, mistralai
- **Vector DB / Embeddings:** ChromaDB, sentence-transformers
- **Utilities:** python-dotenv, deep-translator


**APIs / External Services (no keys included)**
- Mistral / LangChain Mistral integration (for LLMs)
- Hugging Face Hub (for model downloads & embeddings)
- Deep Translator (Google backend) for Hindi → English translation (optional)

Note: The project primarily uses local Whisper for transcription; network APIs are optional depending on your configuration and model choices.


**Folder / File Structure**
```
Ai_Video_Assisstance_Using_RAG/
├── app.py                 # Streamlit web UI
├── main.py                # CLI entry point / pipeline runner
├── requirements.txt       # Python dependencies
├── req2.txt               # (additional/alternative deps)
├── core/                  # Core pipeline modules
│   ├── extractor.py
│   ├── rag_engine.py
│   ├── summarize.py
│   ├── transcriber.py
│   └── vector_store.py
├── utils/
│   └── audio_processor.py
├── downloades/            # (downloads / working audio files)
└── README.md
```


**How to execute on your system**
1. Install system prerequisites

- Install FFmpeg (required for audio processing):

Ubuntu/Debian:
```bash
sudo apt update
sudo apt install ffmpeg
```

macOS (Homebrew):
```bash
brew install ffmpeg
```

Windows: Download build from https://ffmpeg.org and add to PATH.

2. Create & activate a virtual environment (recommended)
```bash
python -m venv .venv
source .venv/bin/activate   # Linux / macOS
.venv\Scripts\activate    # Windows (PowerShell/CMD)
```

3. Install Python dependencies
```bash
pip install -r requirements.txt
```

Optional (faster) alternative using `uv`:
```bash
uv pip install -r requirements.txt
```

4. Add environment variables (optional)
- Create a `.env` file in the project root for any API keys or configuration required by `core/rag_engine.py` or LangChain integrations. Do NOT store keys in source control.

5. Run the Streamlit web UI (recommended for interactive use)
```bash
streamlit run app.py
```

6. Or run the CLI pipeline
```bash
python main.py
```


**Common troubleshooting**
- If you see `ModuleNotFoundError` for packages like `yt_dlp`, ensure your virtual environment is activated and dependencies were installed into that environment.
- Whisper requires a CUDA-enabled PyTorch build if you plan to run large models on GPU; otherwise CPU mode will work but slower.


**Workflow (Input → Output)**

Input options:
- YouTube URL (downloaded via `yt-dlp`)
- Local video/audio file path

Pipeline steps (high-level):
1. Download / load audio → `utils/audio_processor.py`
2. Chunk & pre-process audio → `utils/audio_processor.py`
3. Transcribe audio (Whisper) → `core/transcriber.py`
4. Summarize & generate title → `core/summarize.py`
5. Extract action items, decisions, questions → `core/extractor.py`
6. Build RAG chain (embed transcript into ChromaDB & create retriever) → `core/rag_engine.py`
7. Serve results via Streamlit (`app.py`) or print to console (`main.py`)

Output:
- Transcript text
- Auto-generated title
- Summary of the meeting/video
- Action items, key decisions, open questions
- RAG chain / retriever ready for Q&A


**Extras & Suggestions**
- To speed up transcription, use a GPU-enabled PyTorch and install matching CUDA toolkit.
- Pin or audit dependency versions in `requirements.txt` when deploying.
- Add CI checks or a small `Makefile` for common commands (setup, tests, run).

---

If you'd like, I can:
- Add a small `README` badge and usage examples for common cases
- Create a `.env.example` with variable names the project expects
- Add a `Makefile` or `scripts` folder with convenience commands

