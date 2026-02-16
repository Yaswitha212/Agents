# Multi-Agent Research System

A powerful, stateful multi-agent system built with **LangGraph**, **Gemini**, and **Tavily Search**. This system features a collaboration between a Researcher agent and a Writer agent to provide comprehensive answers to user queries with built-in memory persistence.

## 🚀 Features

- **Multi-Agent Collaboration**: 
  - **Researcher Agent**: Uses Tavily Search to find the latest information on the web.
  - **Writer Agent**: Synthesizes research findings into a well-structured, engaging final response.
- **Stateful Memory**: Uses LangGraph's `MemorySaver` to maintain conversation history across multiple turns within a thread.
- **Modern AI Stack**: Built with `langgraph`, `langchain-google-genai` (Gemini), and `langchain-tavily`.

## 🛠️ Project Structure

```text
AGENT/agents/
├── main.py          # Entry point for the CLI application
├── graph.py         # LangGraph workflow definition and compilation
├── agents.py        # Agent definitions (Researcher and Writer)
├── tools.py         # Custom tools (Tavily Search)
├── state.py         # Typed state definition for the graph
├── requirements.txt # Project dependencies
└── .env             # Environment variables (API Keys)
```

## ⚙️ Setup

### 1. Prerequisites
- Python 3.10+
- A Google Gemini API Key ([Get one here](https://aistudio.google.com/))
- A Tavily API Key ([Get one here](https://tavily.com/))

### 2. Installation
Clone the repository and install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configuration
Create a `.env` file in the `AGENT/agents/` directory with your API keys:

```text
GOOGLE_API_KEY=your_google_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

## 📖 Usage

Run the main script to start the interactive session:

```bash
python main.py
```

1. **Enter a Thread ID**: This allows the system to remember your conversation. You can use any string (e.g., `session_1`).
2. **Start Chatting**: Ask the agents to research any topic. Type `exit` or `quit` to stop.

## 🧪 Testing

You can verify the memory persistence feature by running the included test script:

```bash
python test_memory.py
```

This script will:
1. Start a session with a specific Thread ID.
2. Tell the agent a name.
3. Start a new run with the same Thread ID and ask for the name.
4. Verify if the agent correctly recalls the information.

## ⚠️ Troubleshooting

- **Quota Exceeded (429)**: This happens if you are on the Gemini Free Tier and have made too many requests. Wait for your quota to reset or upgrade your plan.
- **Model Not Found (404)**: If `gemini-1.5-flash` is not found, the code is configured to try `gemini-1.5-flash-latest`. You can adjust the model name in `agents.py`.
- **Search Failures**: Ensure your `TAVILY_API_KEY` is correct and has active credits.
