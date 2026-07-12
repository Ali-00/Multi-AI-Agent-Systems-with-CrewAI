# 🤖 Multi AI Agent Systems with CrewAI

A collection of hands-on implementations exploring **multi-agent AI systems using CrewAI**.

This repository demonstrates how multiple specialized AI agents can collaborate, delegate tasks, use tools, and solve complex workflows powered by Large Language Models (LLMs).

The projects cover different real-world applications of **agentic AI**, including research automation, customer support, outreach, financial analysis, and job application automation.

> Inspired by concepts learned from the **DeepLearning.AI Multi AI Agent Systems with CrewAI** course.

---

## 🚀 What are Multi-Agent AI Systems?

Instead of using a single LLM for every task, multi-agent systems divide complex problems among specialized agents.

Each agent has:

- 🎭 A specific role
- 🎯 A defined goal
- 📖 Background context
- 🛠️ Available tools
- 📋 Assigned tasks

Agents collaborate to complete workflows that require planning, reasoning, research, and decision-making.

---

## 📂 Projects Included

## 🔎 Research & Write Article

**Notebook:** `research_write_article.ipynb`

A multi-agent workflow where AI agents collaborate to research a topic, gather information, and generate a structured article.

**Concepts explored:**

- Research agents
- Content generation
- Agent collaboration
- Task delegation

---

## 💬 Customer Support

**Notebook:** `customer_support.ipynb`

An AI customer support system using specialized agents to handle customer queries and provide helpful responses.

**Concepts explored:**

- Customer service automation
- Agent roles
- Context-aware responses
- Workflow design

---

## 📢 Tools & Customer Outreach

**Notebook:** `tools_customer_outreach.ipynb`

A multi-agent outreach workflow demonstrating how agents can use tools to automate customer engagement tasks.

**Concepts explored:**

- Agent tools
- External capabilities
- Automated outreach
- Tool-based reasoning

---

# 🏗️ General Multi-Agent Architecture

```text
                 User Request
                      |
                      ↓
              AI Agent Crew
                      |
       ┌──────────────┼──────────────┐
       ↓              ↓              ↓
  Research Agent  Analysis Agent  Writing Agent
       |              |              |
       └──────────────┼──────────────┘
                      ↓
              Final AI Output
```

---

# 🛠️ Tech Stack

- Python
- CrewAI
- Large Language Models (LLMs)
- Prompt Engineering
- Jupyter Notebook
- AI Agent Frameworks

---

# 📁 Repository Structure

```text
.
├── research_write_article.ipynb
├── customer_support.ipynb
├── tools_customer_outreach.ipynb
├── collaboration_financial_analysis.ipynb
├── job_application_crew.ipynb
├── tasks_event_planning.ipynb
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation & Setup

## Clone the repository

```bash
git clone https://github.com/Ali-00/multi-agent-systems-crewai.git

cd multi-agent-systems-crewai
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Configure API Keys

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key_here
```

---

# ▶️ Running the Notebooks

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open any notebook and execute the cells sequentially.

---

# 🎯 Key Learnings

Through these projects, I explored:

- Designing autonomous AI agents
- Building collaborative agent workflows
- Creating task-driven AI systems
- Using tools with LLM agents
- Applying agentic AI patterns to real-world scenarios
- Automating complex workflows with AI

---

# 🔮 Future Improvements

Possible extensions:

- Integrate Retrieval-Augmented Generation (RAG)
- Add vector databases for long-term knowledge
- Build production APIs using FastAPI
- Add agent evaluation and monitoring
- Deploy workflows using cloud infrastructure

---

# 📚 References
- CrewAI Documentation

---

# 👨‍💻 Author

**Muzamal Ali**  
Data Scientist / AI Engineer
