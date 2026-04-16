# 🎥 Multimodal AI Video Summarizer Agent

A powerful AI-driven video understanding system that lets users upload videos and interact with them through natural language questions, generating intelligent summaries, insights, and contextual analysis in real time.

---

## 🚀 Features

- 🎥 Upload and analyze video files (`mp4`, `mov`, `avi`)
- 🤖 Powered by **Google Gemini 2.0 Flash (Multimodal AI)**
- 💬 Ask natural language questions about video content
- 🌐 Web-enhanced responses using DuckDuckGo search tool
- ⚡ Real-time AI processing with Streamlit UI
- 🧠 Agent-based reasoning using Phidata Agent
- 🗂 Temporary secure video handling with auto-cleanup

---

## 🧠 How It Works

1. Upload a video file through Streamlit UI
2. Video is temporarily stored locally
3. Video is uploaded to Google Gemini API
4. System waits until video processing is complete
5. User enters a query about the video
6. AI Agent:
   - Analyzes video content using Gemini multimodal capabilities
   - Optionally uses DuckDuckGo for additional context
7. Returns a detailed, structured response

---

## 🏗️ Tech Stack

- Streamlit (Frontend UI)
- Google Gemini 2.0 Flash (Multimodal AI Model)
- Phidata Agent Framework (`phi.agent`)
- Google Generative AI API (`google.generativeai`)
- DuckDuckGo Search Tool
- Python

---

## 📦 Installation

### Clone the repository

```bash
git clone https://github.com/Tolety-Jayasree/AI-Video-Summarizer-Agent.git
cd AI-Video-Summarizer-Agent
cd "Video Summarizer"
```

### Create virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

### Install dependencies

```bash
pip install -r requirements.txt
```

## 🔑 Environment Variables

Create a `.env` file in the `Video Summarizer` directory:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

## ▶️ Run the Application

```bash
streamlit run app.py
```

Then open:

```text
http://localhost:8501
```

## 🖥️ Usage

- Upload a video file.
- Enter your question, such as:
- "Summarize this video"
- "What is happening in this video?"
- "Explain key events step by step"
- Click Analyze Video.
- Get AI-generated insights instantly.

## 📌 Example Use Cases

- 🎓 Lecture/video summarization
- 🧑‍🏫 Educational content analysis
- 🎥 Meeting recording insights
- 🔍 Surveillance video understanding
- 🧪 Multimodal AI research experiments

## 📁 Project Structure

```text
AI-Video-Summarizer-Agent/
|-- README.md
`-- Video Summarizer/
    |-- app.py
    |-- requirements.txt
    `-- .env
```

Built by Jaya Sree Tolety  
AI/ML Engineer | LLMs | RAG Systems | Agentic AI
