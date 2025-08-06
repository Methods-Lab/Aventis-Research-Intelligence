# 🛡️ Aventis Research Intelligence
### Autonomous Enterprise-Grade Research Engine — From Query to Executive Insight

<p align="center">
  <a href="https://python.org"><img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://langchain-ai.github.io/langgraph/"><img src="https://img.shields.io/badge/LangGraph-State_Machine-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"></a>
  <a href="https://deepseek.com"><img src="https://img.shields.io/badge/DeepSeek_V3-Primary_Engine-6366F1?style=for-the-badge" alt="DeepSeek"></a>
  <a href="https://streamlit.io"><img src="https://img.shields.io/badge/Streamlit-Glassmorphism_UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"></a>
</p>

---

## 📖 Overview

**Aventis AI** is a state-of-the-art autonomous research agent designed to bridge the gap between simple web searches and high-level executive synthesis. Built on a sophisticated **LangGraph state machine architecture**, Aventis doesn't just surface information—it reasons, cross-references, and evaluates sources to produce production-ready executive reports in seconds.

By leveraging **DeepSeek-V3** (with Anthropic and OpenAI fallbacks), Aventis executes a multi-stage cognitive pipeline that mimics the workflow of a senior research analyst.

[**Project Architecture**](#-architecture) | [**High-Level Design**](#-design-system) | [**Quick Start**](#-getting-started) | [**Roadmap**](#-future-vision)

---

## ⚡ Key Differentiators

| Feature | InsightEngine (Legacy) | Aventis AI (Enterprise) |
| :--- | :--- | :--- |
| **Logic Engine** | Basic Loop | Multi-Node LangGraph State Machine |
| **Data Scope** | Snippet-based | Deep Content Scraping (10k+ chars) |
| **Source Validation** | Basic check | Multi-angle cross-referencing |
| **Architecture** | Flat Directory | Modular Package-First Structure |
| **UI/UX** | Standard | Premium Glassmorphism Interface |

---

## 🏗️ Architecture: The 5-Stage Cognitive Pipeline

Aventis operates via a Directed Acyclic Graph (DAG) consisting of five specialized agentic nodes:

### 1. 🛰️ Strategic Planner
Analyzes user intent to decompose complex objectives into a structured 5-query search matrix. It identifies required technical depths and source classifications (Academic, Industrial, News).

### 2. 🔍 Knowledge Retrieval
Executes privacy-first search vectors via DuckDuckGo. It retrieves structured metadata for top results, providing the scraper with high-precision targets.

### 3. 🕷️ Deep Scraper
Autonomous crawler that navigates beyond snippets. It extracts full-page content, cleans HTML via BeautifulSoup4, and handles bot-detection through browser-mimicking headers.

### 4. 🔬 Cognitive Synthesis
The "Analyst" node. It receives the high-density corpus from the scraper, identifies contradictions, extracts key facts, and maps evidence to the original research objectives.

### 5. 📄 Executive Writer
Compiles findings into a professional Markdown document. Features structured summaries, detailed thematic analysis, and a comprehensive citation index.

---

## 🎨 Premium UI Design

Aventis features a custom-engineered Streamlit interface designed for productivity:
- **Glassmorphism Sidebar**: Semi-transparent methodological indicators.
- **Radial Gradient Aesthetics**: Optimized for low-eye-strain research sessions.
- **Dynamic Status Tracking**: Real-time observability of the agent's internal thought process.
- **Artifact Governance**: Automatic timestamped report persistence to the `outputs/` directory.

---

## 🚀 Getting Started

### Standard Installation

```bash
# Clone the repository
git clone https://github.com/Ismail-2001/Aventis-AI.git
cd Aventis-AI

# Create virtual environment
python -m venv venv
source venv/bin/activate  # venv\Scripts\activate on Windows

# Install production dependencies
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the root directory:

```env
DEEPSEEK_API_KEY=sk_...
# Optional Fallbacks
ANTHROPIC_API_KEY=sk_...
OPENAI_API_KEY=sk_...
```

### Launching the Engine

```bash
streamlit run aventis/app.py
```

---

## 📂 Project Structure

```text
Aventis-AI/
├── aventis/                # Core logic package
│   ├── agent/             # LangGraph state machine & nodes
│   ├── config/            # Environment & app settings
│   ├── utils/             # Scrapers & text processors
│   └── app.py             # Streamlit premium entry point
├── docs/                   # Engineering documentation
├── outputs/               # Persistent report storage
├── tests/                 # Unit & Integration suite
├── .env.example           # Configuration template
├── pyproject.toml         # Modern project metadata
└── requirements.txt       # Dependency manifest
```

---

## 🗺️ Future Vision

- [ ] **Phase 2: Iterative Refinement** — Multi-pass research loops for extreme depth.
- [ ] **Phase 3: Multi-Format Export** — Native PDF/DOCX generation with charting.
- [ ] **Phase 4: Collaborative Swarms** — Multiple agents debating findings before reporting.

---

## 🤝 Contribution Guidelines

We follow **FAANG-standard** code quality:
1. Fork the repository.
2. Implement your feature with full type hinting and docstrings.
3. Ensure all tests pass.
4. Submit a PR against `main`.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<p align="center">
  Built with ❤️ by <b>Ismail Sajid</b><br/>
  <i>Empowering Intelligence through Autonomy</i>
</p>