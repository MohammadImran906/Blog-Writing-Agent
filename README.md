# 🤖 Blog Writing Agent
### An AI-Powered Multi-Agent System for Automated, Research-Driven Blog Generation

<p align="center">
  An intelligent blog generation system that researches, plans, writes, and enhances high-quality blog articles using Agentic AI and parallel LLM workflows.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/LangGraph-Agent%20Orchestration-green" />
  <img src="https://img.shields.io/badge/LangChain-LLM%20Integration-orange" />
  <img src="https://img.shields.io/badge/OpenAI-GPT--4.1--mini-black?logo=openai" />
  <img src="https://img.shields.io/badge/Streamlit-Frontend-red?logo=streamlit" />
  <img src="https://img.shields.io/badge/Gemini-AI%20Image%20Generation-blue?logo=google" />
</p>

---

## 📌 Overview

**Blog Writing Agent** is an AI-powered multi-agent application designed to automate the complete blog creation process.

Instead of generating an entire article through a single LLM response, the system follows a structured, planning-first approach using **LangGraph and LangChain**.

Given a topic, the agent intelligently determines whether external research is required, gathers relevant information, creates a structured writing plan, and distributes individual sections among parallel AI workers.

The generated sections are then combined into a complete Markdown article, with optional AI-generated images and diagrams using Google's Gemini image model.

The application also provides an interactive Streamlit interface where users can monitor execution progress, review research evidence, preview generated articles, explore images, and download their final content.

### 🎯 Project Goals

- Automate end-to-end blog creation using Agentic AI.
- Generate structured and logically organized articles.
- Incorporate external research for information-sensitive topics.
- Improve content generation through parallel execution.
- Enhance articles with relevant AI-generated visuals.
- Provide an interactive environment for reviewing and downloading content.

---

## ✨ Key Features

### 🧠 1. Intelligent Research Routing
Automatically determines whether a topic requires external research or can be handled using existing model knowledge.

Supports three research modes:

- `closed_book` – For evergreen topics that do not require external research.
- `hybrid` – Combines general knowledge with recent information.
- `open_book` – Designed for time-sensitive topics, recent developments, and news roundups.

### 🔎 2. Automated Web Research
- Integrates Tavily Search API for web information retrieval.
- Dynamically generates relevant search queries.
- Collects source titles, URLs, snippets, and publication dates.
- Converts retrieved information into structured evidence.
- Removes duplicate sources.
- Applies recency filtering for time-sensitive research.

### 📋 3. Structured Blog Planning
The Orchestrator creates a detailed writing plan before content generation.

The plan includes:
- Blog title
- Target audience
- Writing tone
- Blog category
- Section titles
- Section objectives
- Key discussion points
- Target word counts
- Research and citation requirements

### ⚡ 4. Parallel AI Content Generation
Uses LangGraph's parallel worker execution to generate individual blog sections concurrently.

Each worker receives its assigned task, writing requirements, and relevant research evidence.

The generated sections are subsequently collected and merged in their original task order.

### 📚 5. Evidence-Aware Content Generation
Research-backed sections can use retrieved evidence and source information to support factual claims.

This helps create more informative and context-aware articles.

### 🎨 6. AI-Powered Image Generation
Integrates Google's Gemini image generation model to enhance generated articles.

- Identifies sections where visuals can improve understanding.
- Creates structured image specifications.
- Generates relevant images and diagrams.
- Supports up to three planned images per article.
- Automatically inserts generated images into Markdown content.

### 🖥️ 7. Interactive Streamlit Dashboard

The application provides an interactive interface with dedicated sections:

| Section | Functionality |
|---|---|
| Plan | View the generated blog outline and writing tasks |
| Evidence | Explore retrieved research sources |
| Markdown Preview | Read the complete generated article |
| Images | View generated images and visual assets |
| Logs | Monitor workflow execution and progress |

### 📂 8. Past Blog Management
- Automatically detects previously saved Markdown articles.
- Allows users to select and reload existing blogs.
- Makes previously generated content accessible through the interface.

### ⬇️ 9. Download and Export
Users can export their generated content through:

- Markdown (`.md`) download.
- ZIP bundle containing the Markdown article and available images.
- Separate image ZIP download.

---

## 🏗️ System Architecture

The application follows a multi-stage, graph-based architecture powered by LangGraph.

```mermaid
flowchart TD
    A([User Topic Input]) --> B[Router Node]

    B --> C{Research Required?}

    C -->|Yes| D[Tavily Research]
    C -->|No| E[Orchestrator]

    D --> E

    E --> F[Structured Blog Plan]

    F --> G1[Worker 1]
    F --> G2[Worker 2]
    F --> G3[Worker N]

    G1 --> H[Content Reducer]
    G2 --> H
    G3 --> H

    H --> I[Image Planning]

    I --> J[Gemini Image Generation]

    J --> K[Final Markdown Assembly]

    K --> L[Save Blog and Images]

    L --> M([Streamlit Preview and Downloads])
```

### 🔄 Workflow Explanation

| Stage | Component | Responsibility |
|---|---|---|
| 1 | Router | Determines the research mode |
| 2 | Research | Retrieves relevant web information when required |
| 3 | Orchestrator | Creates a structured blog-writing plan |
| 4 | Workers | Generate individual sections in parallel |
| 5 | Reducer | Combines sections into a complete article |
| 6 | Image Planner | Determines where images are useful |
| 7 | Image Generator | Generates images using Gemini |
| 8 | Final Output | Saves and displays the completed Markdown article |

---

## 🛠️ Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Core application logic |
| Agent Framework | LangGraph | Multi-agent workflow orchestration |
| LLM Framework | LangChain | Model integration and message handling |
| Language Model | OpenAI GPT-4.1-mini | Planning, routing, research synthesis, and writing |
| Web Research | Tavily Search API | External information retrieval |
| Image Generation | Google Gemini | AI-generated images and diagrams |
| Data Validation | Pydantic | Structured outputs and schema validation |
| Frontend | Streamlit | Interactive web interface |
| Data Handling | Pandas | Structured plan presentation |
| Environment Management | python-dotenv | Environment variable management |

---

## 📁 Project Structure

```text
Blog-Writing-Agent/
│
├── blog-writing-agent-main/
│   │
│   ├── bwa_backend.py
│   │   └── Core LangGraph workflow, routing,
│   │       research, planning, parallel workers,
│   │       content reduction, and image generation
│   │
│   ├── bwa_frontend.py
│   │   └── Streamlit interface, workflow progress,
│   │       Markdown preview, image display,
│   │       history, and download functionality
│   │
│   ├── 1_bwa_basic.ipynb
│   │   └── Basic Blog Writing Agent implementation
│   │
│   ├── 2_bwa_improved_prompting.ipynb
│   │   └── Improved prompting techniques
│   │
│   ├── 3_bwa_research.ipynb
│   │   └── Integration of web research capabilities
│   │
│   ├── 4_bwa_research_fine_tuned.ipynb
│   │   └── Refined research and content generation
│   │
│   ├── 5_bwa_image.ipynb
│   │   └── AI image generation integration
│   │
│   ├── tavily_test.ipynb
│   │   └── Tavily API experimentation
│   │
│   ├── README.md
│   │
│   ├── .env
│   │   └── Local API credentials (created by user)
│   │
│   └── images/
│       └── Generated blog images (created at runtime)
│
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/MohammadImran906/Blog-Writing-Agent.git
```

### 2. Navigate to the Project Directory

```bash
cd Blog-Writing-Agent/blog-writing-agent-main
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install langgraph langchain langchain-openai langchain-community pydantic python-dotenv streamlit pandas google-genai
```

### 5. Configure Environment Variables

Create a `.env` file inside the project directory and add your API credentials:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_API_KEY=your_google_api_key
```

| Environment Variable | Description |
|---|---|
| OPENAI_API_KEY | Required for OpenAI LLM integration |
| TAVILY_API_KEY | Required for web research functionality |
| GOOGLE_API_KEY | Required for Gemini image generation |

**Important:** Never expose your API keys or commit your `.env` file to GitHub.

### 6. Run the Application

```bash
streamlit run bwa_frontend.py
```

Once the application starts, Streamlit will provide a local URL, usually:

```text
http://localhost:8501
```

Open the URL in your browser to access the Blog Writing Agent.

---

## 💡 How to Use

1. Launch the application.
2. Enter the topic you want to write about.
3. Select the relevant as-of date.
4. Click the **Generate Blog** button.
5. Monitor the agent's execution through the interface.
6. Review the generated plan and research evidence.
7. Explore the final article in Markdown Preview.
8. Inspect the AI-generated images.
9. Download the completed article or ZIP bundle.
10. Access previously generated articles through Past Blogs.

---

## 📓 Development Journey

This repository also contains a progressive notebook-based development journey that demonstrates the evolution of the Blog Writing Agent.

| Notebook | Development Stage |
|---|---|
| `1_bwa_basic.ipynb` | Building the basic blog generation workflow |
| `2_bwa_improved_prompting.ipynb` | Improving output quality through prompting |
| `3_bwa_research.ipynb` | Adding automated web research |
| `4_bwa_research_fine_tuned.ipynb` | Refining research and generation workflows |
| `5_bwa_image.ipynb` | Integrating AI-powered image generation |
| `tavily_test.ipynb` | Experimenting with Tavily Search integration |

These notebooks provide insight into the project's development and experimentation process.

---

## ⚙️ Configuration Details

- **Text Generation Model:** `gpt-4.1-mini`
- **Image Generation Model:** `gemini-2.5-flash-image`
- **Research Provider:** Tavily Search API
- **Research Modes:** `closed_book`, `hybrid`, `open_book`
- **Research Recency:**
  - Closed Book: 3650 days
  - Hybrid: 45 days
  - Open Book: 7 days
- **Maximum Planned Images:** 3 per article
- **Output Format:** Markdown with optional embedded images

---

## ⚠️ Limitations

- The application requires valid API credentials for its external AI services.
- Research quality depends on Tavily search results and source availability.
- Image generation depends on Gemini API availability and model access.
- Generated articles may require human review and factual verification before publication.
- Generated articles and image assets are stored locally rather than in a database.
- The repository currently does not include a committed `requirements.txt` or production deployment configuration.

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- Support for multiple LLM providers.
- Customizable blog tone, audience, and article length.
- More advanced content quality evaluation.
- Improved source verification and citation handling.
- Persistent blog storage and management.
- Export to PDF and DOCX formats.
- User authentication and personalized workspaces.
- Cloud deployment and API-based access.
- Token usage and generation cost monitoring.

---

## 🔐 Security

- Store API credentials in environment variables.
- Keep `.env` excluded from version control.
- Never expose API keys in source code or notebooks.
- Verify generated content and external sources before publication.

---

## 👨‍💻 Author

**Mohammad Imran**

B.Tech Computer Science & Engineering | AI/ML & Generative AI Enthusiast

- GitHub: [MohammadImran906](https://github.com/MohammadImran906)
- Project Repository: [Blog-Writing-Agent](https://github.com/MohammadImran906/Blog-Writing-Agent)

---

<p align="center">
  <b>Built with Python, Agentic AI, and a passion for intelligent automation.</b>
  <br/>
  If you find this project interesting, consider giving it a ⭐ on GitHub!
</p>
