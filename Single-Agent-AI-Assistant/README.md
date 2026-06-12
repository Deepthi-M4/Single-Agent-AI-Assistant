# 🤖 Single-Agent AI Assistant

A conversational AI assistant built using **LangChain** and **Google Gemini**. This project demonstrates the fundamentals of Agentic AI, including prompt engineering, conversation management, memory handling, and Large Language Model (LLM) integration.

---

## 📌 Overview

This project showcases how to build a **Single AI Agent** capable of interacting with users through natural language conversations.

The assistant processes user queries, maintains conversation history, and generates context-aware responses using Google's Gemini model through LangChain.

This project serves as a foundation for understanding:

- Agentic AI
- Large Language Models (LLMs)
- Prompt Engineering
- LangChain Framework
- Conversational AI Systems

---

## 🎯 Project Objective

The objective of this project is to understand the fundamentals of Agentic AI by building a conversational assistant using LangChain and Google Gemini.

The assistant maintains conversation history and generates intelligent, context-aware responses while demonstrating the core concepts of modern AI application development.

---

## 🚀 Features

- Interactive conversational AI
- Context-aware responses
- Conversation history management
- LangChain message handling
- Google Gemini integration
- Prompt engineering implementation
- Modular and extensible architecture
- Beginner-friendly AI agent design

---

## 🏗️ Architecture

```text
User Input
    │
    ▼
LangChain Messages
    │
    ▼
Google Gemini LLM
    │
    ▼
AI Response
    │
    ▼
Conversation History Update
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Core Programming |
| LangChain | Agent Framework |
| Google Gemini | Large Language Model |
| Google Colab | Development Environment |
| Prompt Engineering | Response Optimization |

---

## 📂 Project Structure

```text
Single-Agent-AI-Assistant/
│
├── SingleAgent.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/Deepthi-M4/Single-Agent-AI-Assistant.git

cd Single-Agent-AI-Assistant
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📦 Requirements

```text
langchain
langchain-core
langchain-google-genai
google-generativeai
```

---

## 🔑 Configure Gemini API Key

Generate an API key from Google AI Studio and configure it:

```python
import os

os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"
```

---

## ▶️ Usage

Open and run:

```text
SingleAgent.ipynb
```

The assistant will start accepting user inputs and generating AI-powered responses.

---

## 📸 Demo

### Example Interaction

```text
You: What is LangChain?

Assistant:
LangChain is an open-source framework used for building applications powered by Large Language Models (LLMs). It provides tools for prompt management, memory, chains, agents, and workflow orchestration.
```

---

## 🔄 Workflow

```text
User Query
     │
     ▼
Conversation History
     │
     ▼
LangChain Processing
     │
     ▼
Google Gemini
     │
     ▼
AI Response
     │
     ▼
Updated Memory
```

---

## 📚 Concepts Demonstrated

### Artificial Intelligence

- Generative AI
- Conversational AI
- Large Language Models (LLMs)

### LangChain

- System Messages
- Human Messages
- Conversation Memory
- LLM Invocation

### Agent Development

- Single-Agent Architecture
- Context Preservation
- Prompt Processing
- Response Generation

---

## 📖 Learning Outcomes

Through this project, I learned:

- LangChain Fundamentals
- LLM Integration
- Prompt Engineering
- Conversation Memory
- Agent Development
- Google Gemini API Usage
- AI Application Development
- Context-Aware Response Generation

---

## 🔮 Future Enhancements

- Multi-Agent Systems
- Retrieval-Augmented Generation (RAG)
- Tool Calling
- Streamlit Web Interface
- FastAPI Deployment
- Persistent Memory
- Voice Assistant Integration
- Vector Database Support

---

## 👩‍💻 Author

### M V S Lakshmi Deepthi

B.Tech Computer Science Engineering

- GitHub: https://github.com/Deepthi-M4
- LinkedIn: https://www.linkedin.com/in/m-v-s-lakshmi-deepthi-b5aaab32a

---

## ⭐ Acknowledgements

This project was developed as part of learning and exploring:

- Agentic AI
- LangChain
- Google Gemini
- Conversational AI Systems

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📄 License

This project is intended for educational and learning purposes.
