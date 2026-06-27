# 🔬 ResearchMind - Multi-Agent AI Research System

An intelligent **Multi-Agent AI Research Assistant** built using **LangChain**, **Google Gemini 2.5 Flash**, **Tavily Search API**, **BeautifulSoup**, and **Streamlit**.

ResearchMind uses multiple AI agents that collaborate to search the web, extract detailed information, generate a structured research report, and review the report for quality.

---

## 🚀 Features

- 🔍 **Search Agent** - Searches the web for recent and reliable information using Tavily Search.
- 📄 **Reader Agent** - Scrapes and extracts clean content from relevant web pages.
- ✍️ **Writer Chain** - Generates a detailed, structured research report.
- 🧐 **Critic Chain** - Reviews and scores the generated report.
- 🌐 **Live Web Search**
- 🎨 **Modern Streamlit UI**
- 📥 **Download Report as Markdown**
- ⚡ Powered by Google Gemini 2.5 Flash

---

# 🏗️ System Architecture

```text
                    User
                      │
                      ▼
             Streamlit Interface
                      │
                      ▼
              Search Agent
          (Searches the Web)
                      │
                      ▼
              Reader Agent
      (Scrapes Relevant Website)
                      │
                      ▼
              Writer Chain
   (Generates Research Report)
                      │
                      ▼
              Critic Chain
 (Reviews & Scores the Report)
                      │
                      ▼
             Final Research Report
```

---

# 📂 Project Structure

```
ResearchMind-AI/
│
├── app.py                 # Streamlit User Interface
├── agents.py              # Search Agent, Reader Agent, Writer & Critic Chains
├── pipeline.py            # Multi-Agent Research Pipeline
├── tools.py               # Web Search & Web Scraping Tools
├── requirements.txt       # Project Dependencies
├── .env.example           # Environment Variables Template
├── .gitignore
└── README.md
```

---

# ⚙️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| Streamlit | Frontend UI |
| LangChain | Agent Framework |
| Google Gemini 2.5 Flash | Large Language Model |
| Tavily Search API | Live Web Search |
| BeautifulSoup | Web Scraping |
| Requests | Fetch Web Pages |
| Python Dotenv | Environment Variables |

---

# 🔄 Workflow

### Step 1

User enters a research topic.

Example:

```
Artificial Intelligence in Healthcare
```

↓

### Step 2

Search Agent searches the internet using Tavily Search.

↓

### Step 3

Reader Agent selects the best source and extracts detailed information.

↓

### Step 4

Writer Chain generates a structured research report.

↓

### Step 5

Critic Chain reviews the report and provides feedback with a score.

↓

### Step 6

Final report is displayed and can be downloaded.

---

# 🧠 AI Agents

## 🔍 Search Agent

Responsible for:

- Searching recent information
- Finding trusted sources
- Returning URLs and snippets

Tool Used:

- Tavily Search API

---

## 📄 Reader Agent

Responsible for:

- Opening the selected webpage
- Extracting meaningful text
- Removing unnecessary HTML elements

Tool Used:

- BeautifulSoup
- Requests

---

## ✍️ Writer Chain

Responsible for:

- Writing professional research reports
- Organizing information into sections
- Creating readable content

---

## 🧐 Critic Chain

Responsible for:

- Reviewing report quality
- Giving strengths
- Suggesting improvements
- Assigning a score

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/mdSohail07/ResearchMind-AI.git
```

Move into the project

```bash
cd ResearchMind-AI
```

Create Virtual Environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

Example:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
TAVILY_API_KEY=YOUR_TAVILY_API_KEY
```

---

# ▶️ Run the Project

```bash
streamlit run app.py
```

The application will open in your browser.

---

# 📸 Screenshots

## Home Page

(Add Screenshot Here)

---

## Generated Research Report

(Add Screenshot Here)

---

# 📈 Future Improvements

- Multi-source research
- PDF Report Export
- Citation Generation
- Memory-enabled Agents
- LangGraph Workflow
- Fact Verification Agent
- Research History
- User Authentication
- Multi-LLM Support

---

# 📚 Key Concepts Demonstrated

- Multi-Agent AI
- LangChain Agents
- Tool Calling
- Prompt Engineering
- Web Search
- Web Scraping
- AI Report Generation
- AI Evaluation
- Streamlit Application Development

---

# 🤝 Contributing

Contributions are welcome!

Feel free to fork this repository and submit a Pull Request.

---

# 👨‍💻 Author

**Md Sohail**

- 🎓 B.Tech Computer Science Engineering
- 💻 AI | Python | Full Stack Development
- 🌐 GitHub: https://github.com/mdSohail07

---

# ⭐ Support

If you found this project helpful,

⭐ Star this repository on GitHub!

---