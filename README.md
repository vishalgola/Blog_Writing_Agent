<<<<<<< HEAD
<div align="center">

# ✍️ Blog Writing Agent

**An autonomous, multi-agent technical blog writer built with LangGraph, Groq and Streamlit.**

Give it a topic. It decides whether research is needed, plans the outline, writes every section in parallel, adds diagrams, and hands you a polished Markdown post.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Workflow-1C3C3C)
![LangChain](https://img.shields.io/badge/LangChain-Powered-1C3C3C?logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)

</div>

---

## 📸 Demo

<div align="center">

![Blog Writing Agent UI](assets/demo.png)

*Generating a December 2026 news roundup: the plan, evidence, Markdown preview, images and logs each get their own tab.*

</div>

---

## ✨ Features

- **🧭 Smart routing:** a router node decides whether the topic needs web research before any writing starts.
- **🔎 Three grounding modes:** `closed_book` for evergreen topics, `hybrid` for evergreen plus fresh examples, and `open_book` for news and "latest" topics.
- **🌐 Live research:** Tavily search results are distilled into deduplicated, recency-filtered evidence items.
- **🧩 Structured planning:** an orchestrator produces a typed plan (5–9 sections, each with a goal, bullets, target word count and flags for research, citations and code).
- **⚡ Parallel writing:** every section is written by its own worker via LangGraph `Send` fan-out.
- **🛡️ Anti-hallucination guardrails:** in `open_book` mode, claims must link to a provided source or the section says *"Not found in provided sources."*
- **🖼️ Automatic diagrams:** an editor step decides whether up to 3 images would help, inserts placeholders and generates the images.
- **📂 Past blogs sidebar:** reload any previously generated `.md` file with one click.
- **📦 One-click export:** download the Markdown alone, or a ZIP bundle with Markdown and images.
- **🔍 Transparent execution:** watch the graph run node by node in the UI.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A([Topic + As-of date]) --> B[Router]
    B -->|needs research| C[Research - Tavily]
    B -->|closed book| D[Orchestrator]
    C --> D
    D -->|fan-out| W1[Worker 1]
    D -->|fan-out| W2[Worker 2]
    D -->|fan-out| W3[Worker N]
    W1 --> R
    W2 --> R
    W3 --> R
    subgraph R [Reducer subgraph]
        direction TB
        M[merge_content] --> I[decide_images] --> G[generate_and_place_images]
    end
    R --> Z([Markdown blog + images])
```

| Stage | What it does |
|---|---|
| **Router** | Picks the mode (`closed_book` / `hybrid` / `open_book`), sets the recency window and generates search queries. |
| **Research** | Runs Tavily searches and distills the raw results into `EvidenceItem` objects. |
| **Orchestrator** | Builds a structured `Plan`: title, audience, tone, blog kind and tasks. |
| **Workers** | Write each section in parallel, following the plan and citing evidence. |
| **Reducer** | Merges sections in order, plans images, generates them and writes the final `.md`. |

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph |
| LLM framework | LangChain |
| LLM provider | Groq (default: `llama-3.3-70b-versatile`) |
| Web research | Tavily |
| Image generation | Google Gemini image model (optional) |
| Data validation | Pydantic |
| Frontend | Streamlit |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/blog_writing_agent.git
cd blog_writing_agent
```

### 2. Create a virtual environment

```bash
python -m venv myenv

# Windows
myenv\Scripts\activate
# macOS / Linux
source myenv/bin/activate
```

### 3. Install dependencies

```bash
pip install langgraph langchain-core langchain-groq langchain-community \
            python-dotenv pydantic streamlit pandas tavily-python google-genai
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
# Required
GROQ_API_KEY=your_groq_api_key

# Optional: web research for hybrid / open_book topics
TAVILY_API_KEY=your_tavily_api_key

# Optional: AI-generated diagrams (Gemini image model)
GOOGLE_API_KEY=your_google_api_key

# Optional: override the default Groq model
GROQ_MODEL=llama-3.3-70b-versatile
```

> Without `TAVILY_API_KEY`, research is skipped and the agent writes from the model's own knowledge.
> Without `GOOGLE_API_KEY`, image generation fails gracefully. The blog is still produced, with each image's prompt left as a note.

### 5. Run the app

```bash
streamlit run bwa_frontend.py
```

Open the URL Streamlit prints (usually `http://localhost:8501`), enter a topic, pick an as-of date and click **🚀 Generate Blog**.

---

## 🕹️ Usage

1. Type a topic in the sidebar, for example `Agentic RAG in production` or `Latest open-source LLM releases`.
2. Choose the **as-of date**. This anchors the recency window for research.
3. Click **Generate Blog** and follow the progress live.
4. Explore the results in the tabs:

| Tab | Shows |
|---|---|
| 🧩 **Plan** | Title, audience, tone, blog kind and a table of every section task. |
| 🔎 **Evidence** | Sources the research step collected. |
| 📝 **Markdown Preview** | The rendered blog with download buttons. |
| 🖼️ **Images** | The image plan and generated visuals. |
| 🧾 **Logs** | Raw per-node execution events. |

---

## 📁 Project Structure

```
blog_writing_agent/
├── bwa_backend.py     # LangGraph workflow: router, research, orchestrator, workers, reducer
├── bwa_frontend.py    # Streamlit UI
├── assets/
│   └── demo.png       # README screenshot
├── images/            # Generated blog images (created at runtime)
├── *.md               # Generated blogs (created at runtime)
├── .env               # API keys (never commit this)
└── README.md
```

---

## 🎛️ Customization

- **Switch the model:** set `GROQ_MODEL` in `.env`. Pick a Groq model that supports tool calling.
- **Change the writing style:** edit the `*_SYSTEM` prompts in `bwa_backend.py` (`ROUTER_SYSTEM`, `ORCH_SYSTEM`, `WORKER_SYSTEM`, and so on).
- **Tune research depth:** adjust the query cap and `max_results` in `research_node`.
- **Limit images:** change the "max 3 images" rule in `DECIDE_IMAGES_SYSTEM`.

---

## ⚠️ Notes & Limitations

- Sections are written in parallel, so Groq's free tier can hit rate limits on long posts. Retries are built in, but a smaller model or fewer sections helps.
- Treat generated posts as drafts. Verify facts and links before publishing.
- Groq does not offer image generation, so diagrams still use the Gemini image API.

---

## 🗺️ Roadmap

- [ ] Human-in-the-loop approval of the outline before writing
- [ ] Export to HTML and PDF
- [ ] Persist plan and evidence alongside each saved blog
- [ ] Support for additional LLM providers

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome. Fork the repo, create a feature branch and open a pull request.

---

## 👤 Author

**Vishal Prajapati**
B.Tech, Robotics & Artificial Intelligence, JC Bose University of Science & Technology, YMCA

---

<div align="center">

⭐ If you found this project useful, consider giving it a star.

</div>
=======
# Blog_Writing_Agent
>>>>>>> d29a50e4653fb64138ec8693565d54a092d5104b
