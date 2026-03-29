# 🔮 Oracle Pro: AI-Powered Legacy Code Documentation

A sophisticated AI-driven documentation platform that transforms complex legacy code into clear, structured analysis using a multi-agent MCP (Model Context Protocol) architecture.

## 🎯 Overview

Oracle Pro automatically generates professional documentation for legacy codebases by analyzing code at the line-by-line level. Using a specialized MCP Agent framework, it orchestrates multiple AI agents to provide security validation, logical breakdowns, and quality assurance—all through an elegant Streamlit interface.

## 🏗️ MCP Agent Architecture

The core of Oracle Pro is built on a **three-agent MCP orchestration system**:

```
┌─────────────────────────────────────────┐
│      OracleOrchestrator                 │
│   (Workflow Controller & Pipeline)       │
└──────────────┬──────────────────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
    ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐
│Security│ │ Logic  │ │ Review │
│Agent   │ │Agent   │ │Agent   │
└────────┘ └────────┘ └────────┘
    │          │          │
    └──────────┼──────────┘
               │
        Output Documentation
```

### Agent Components

#### 1. **SecurityAgent** 🛡️
- **Purpose:** Pre-analysis security validation
- **Responsibilities:**
  - Malware detection and code safety checks
  - Identifies potentially dangerous patterns
  - Ensures code integrity before processing
- **File:** [mcp_servers/security_mcp.py](mcp_servers/security_mcp.py)

#### 2. **LogicAgent** 📖
- **Purpose:** Line-by-line code analysis and breakdown
- **Responsibilities:**
  - Generates detailed explanations for each code line
  - Structures output with summaries, breakdowns, and logic flows
  - Uses GPT-4o for advanced natural language analysis
  - Provided contextual reasoning for code functionality
- **File:** [mcp_servers/logic_mcp.py](mcp_servers/logic_mcp.py)
- **Key Feature:** Structured prompting for consistent documentation format

#### 3. **ReviewAgent** ✅
- **Purpose:** Output quality assurance and verification
- **Responsibilities:**
  - Cross-references generated documentation
  - Validates accuracy and completeness
  - Adds verification headers for UI presentation
  - Ensures output meets professional standards
- **File:** [mcp_servers/review_mcp.py](mcp_servers/review_mcp.py)

### Orchestration Flow

```
User Input
    ↓
[File Upload / Manual Snippet]
    ↓
OracleOrchestrator.run_full_process()
    ↓
Security Check → Logic Analysis → Review & Validate
    ↓
Professional Documentation Output
    ↓
[Display in UI / Export as PDF]
```

## 🚀 Line-by-Line Breakdown Feature

The **Line-by-Line Breakdown** is the core analytical feature that transforms code understanding:

### How It Works

1. **Code Ingestion**: User uploads or pastes code snippet
2. **Security Pre-check**: SecurityAgent validates safety
3. **Intelligent Parsing**: LogicAgent analyzes each line with context
4. **Structured Output**:
   ```
   🎯 Summary
   [High-level overview of code purpose]
   
   🔍 Line-by-Line Breakdown
   - **Line [N]:** `[Code]` → [Detailed explanation]
   - **Why:** [Contextual reasoning]
   
   🧠 Deep-Dive Sub-Points
   [Advanced concepts and implications]
   
   ⚙️ Logic Flow
   [Step-by-step execution flow]
   ```
5. **Quality Review**: ReviewAgent validates completeness
6. **Final Delivery**: PDF export or UI display

### Example Output Structure

```
🎯 Summary
This function processes user input and returns formatted results.

🔍 Line-by-Line Breakdown
- **Line 1:** `import os` → Imports OS module for system interactions
  - **Why:** Required for file system operations

- **Line 2:** `def process(data):` → Defines main processing function
  - **Why:** Encapsulates logic for reusability

⚙️ Logic Flow
1. Import dependencies
2. Accept input parameter
3. Process data
4. Return formatted output
```

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | Streamlit | Interactive web UI |
| **LLM** | GPT-4o (OpenAI) | Advanced code analysis |
| **Vector DB** | ChromaDB | RAG memory management |
| **Embeddings** | OpenAI Embeddings | Semantic search capabilities |
| **PDF Generation** | ReportLab | Professional document export |
| **Framework** | LangChain | LLM orchestration |
| **Config** | python-dotenv | Environment management |

## 📁 Project Structure

```
mcp-legacy-doc-oracle/
├── app.py                    # Streamlit main application
├── requirements.txt          # Python dependencies
│
├── core/
│   ├── orchestrator.py       # MCP orchestration pipeline
│   ├── rag_engine.py        # RAG-based memory system
│   └── __init__.py
│
├── mcp_servers/
│   ├── security_mcp.py      # Security validation agent
│   ├── logic_mcp.py         # Line-by-line analysis agent
│   ├── review_mcp.py        # Quality review agent
│   └── __pycache__/
│
├── utils/
│   ├── file_processor.py    # File I/O utilities
│   ├── pdf_generator.py     # PDF export utilities
│   └── __init__.py
│
├── Test\ data/              # Sample files for testing
│   ├── api_service.js.txt
│   ├── fibonacci.py.txt
│   ├── filter_data.py.txt
│   └── UserProcessor.java.txt
│
└── README.md               # This file
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- OpenAI API Key
- pip (Python package manager)

### Installation

1. **Clone or download the repository:**
   ```bash
   cd mcp-legacy-doc-oracle
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   ```bash
   # Create a .env file in the root directory
   echo OPENAI_API_KEY=your_api_key_here > .env
   ```

### Running the Application

```bash
streamlit run app.py
```

The application will open in your browser at `http://localhost:8501`

## 💡 How to Use

1. **Upload Code Files** (Sidebar):
   - Select "File Upload" mode
   - Upload one or more code files (any language)
   - Or select "Manual Snippet" to paste code directly

2. **Select Active File**:
   - Choose which file to analyze from the dropdown

3. **Run Analysis**:
   - Click the "🪄 Run Line-by-Line Analysis" button
   - Watch the real-time status as agents process your code:
     - 🛡️ Security scan
     - 📖 Logic breakdown
     - ✅ Final review

4. **View & Export**:
   - Read the detailed analysis in the right panel
   - Download as PDF for documentation purposes

## 🎨 User Interface Features

- **Responsive Layout**: Two-column design (input | output)
- **Professional Styling**: Modern gradient backgrounds with clean typography
- **Real-time Status**: Live progress updates during analysis
- **Code Display**: Syntax-highlighted code with line numbers
- **PDF Export**: One-click professional document generation
- **Dark/Light Support**: Adapts to system preferences

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=sk-your-api-key-here
```

### Customization

- **Model**: Change GPT model in [mcp_servers/logic_mcp.py](mcp_servers/logic_mcp.py#L11)
- **Temperature**: Adjust creativity parameter (0.1 = deterministic, higher = creative)
- **Prompt Structure**: Modify templates in LogicAgent for different output formats

## 🔐 Security

- All code analysis is handled locally after upload
- API calls only go to OpenAI for LLM processing
- No code is stored on external servers
- SecurityAgent validates code before analysis begins

## 📊 Supported Languages

Oracle Pro works with any programming language:
- ✅ Python
- ✅ JavaScript/TypeScript
- ✅ Java
- ✅ C/C++
- ✅ SQL
- ✅ And more...

## 🚧 Advanced Features

### RAG Engine
The [RAGEngine](core/rag_engine.py) provides memory management:
- Text chunking with semantic overlap
- Vector embedding for code similarity
- Efficient retrieval for context-aware analysis

### PDF Generation
Professional PDF exports with:
- Formatted code blocks
- Paginated output
- Clean typography

## 💬 Support & Contributions

For issues, feature requests, or contributions, please reach out or submit feedback.

## 📝 License

This project is provided as-is for documentation and analysis purposes.

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Powered by [OpenAI GPT-4o](https://openai.com/)
- Vector storage via [ChromaDB](https://www.trychroma.com/)
- LLM orchestration with [LangChain](https://www.langchain.com/)

---

**Oracle Pro** - Transforming Legacy Code Understanding through Intelligent AI Analysis
