# 🤖 AI Multi-Agent System

An intelligent multi-agent AI platform that automatically routes user queries to specialized agents for research, startup validation, and coding interview preparation.

## 🚀 Features

- 🔍 Research Agent for information gathering and analysis
- 💡 Startup Idea Validator for evaluating business ideas
- 💻 Coding Interview Agent for generating interview questions
- 🧠 Conversation Memory for maintaining context
- 🛠️ Tool Integration (Web Search, Code Execution, File Reading)
- 🌐 Interactive Streamlit Web Interface
- ⚡ Modular and Scalable Architecture

## 🏗️ System Architecture

User Query
↓
Manager Agent
↓
┌─────────────────┬─────────────────┬─────────────────┐
│ Research Agent  │ Startup Validator│ Coding Interview│
└─────────────────┴─────────────────┴─────────────────┘
↓
Response Generation
↓
Memory Storage

## 🛠️ Technologies Used

- Python
- Streamlit
- AI Agent Architecture
- Web Search Tools
- Code Execution Utilities
- Memory Management System

## 📂 Project Structure

```text
AI-Multi-Agent-System/
│
├── research_agent/
├── startup_validator/
├── coding_interview_agent/
├── memory/
├── tools/
├── streamlit_app.py
├── main.py
├── llm.py
└── requirements.txt
