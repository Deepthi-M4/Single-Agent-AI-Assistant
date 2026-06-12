# 🤖 Single-Agent AI Assistant

A conversational AI assistant built using **LangChain** and **Google Gemini**. This project demonstrates the fundamentals of Agentic AI, including prompt engineering, conversation management, and LLM integration.

## 🚀 Features

- Interactive conversational AI
- Context-aware responses
- Conversation history management
- LangChain message handling
- Google Gemini integration
- Easily extensible architecture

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

## 🛠️ Tech Stack

- Python
- LangChain
- Google Gemini
- Google Colab
- Prompt Engineering

## 📂 Project Structure

```text
Single-Agent-AI-Assistant/
│
├── SingleAgent.ipynb
├── README.md
└── requirements.txt
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Deepthi-M4/Single-Agent-AI-Assistant.git
cd Single-Agent-AI-Assistant
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 🔑 Configuration

Set your Google Gemini API key:

```python
import os

os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"
```

## ▶️ Usage

Open and run:

```text
SingleAgent.ipynb
```

Example:

```text
You: Recommend a laptop for programming

Assistant:
I recommend a laptop with:
• Intel i5/Ryzen 5 or above
• 16 GB RAM
• 512 GB SSD
• Good battery life
```

## 📚 Concepts Demonstrated

- Large Language Models (LLMs)
- LangChain Fundamentals
- Prompt Engineering
- Conversation Memory
- AI Agent Development
- Gemini API Integration

## 🔮 Future Enhancements

- Multi-Agent Systems
- RAG (Retrieval-Augmented Generation)
- Tool Calling
- Streamlit Web Interface
- FastAPI Deployment
- Persistent Memory

## 👩‍💻 Author

**M V S Lakshmi Deepthi**

GitHub: https://github.com/Deepthi-M4

LinkedIn: https://www.linkedin.com/in/m-v-s-lakshmi-deepthi-b5aaab32a

## ⭐ Acknowledgements

This project was developed as part of learning and exploring Agentic AI, LangChain, and Google Gemini.

If you found this project useful, consider giving it a ⭐ on GitHub.
