# AGENTS
A LangChain-based AI agent that provides city weather and latest news using custom tools with human approval.
README
# City Assistant AI Agent

## Overview
This project is an AI-powered City Assistant built using LangChain and a locally running TinyLlama model. It provides weather information and the latest city news through custom tools.

The agent can decide which tool to use based on the user's question and asks for human approval before executing each tool.

## Features
- **Weather Information:** Fetches current weather, temperature, and conditions using the OpenWeatherMap API.
- **Latest News:** Retrieves the latest news about a city using Tavily Search.
- **Local LLM:** Uses TinyLlama through `ChatLlamaCpp`.
- **Tool Calling:** Uses LangChain tools to connect the LLM with external APIs.
- **Human Approval:** Requests user permission before every tool execution.
- **Interactive Chat:** Allows users to ask multiple questions in a terminal session.

## Technologies Used
- Python
- LangChain
- TinyLlama
- llama-cpp-python
- OpenWeatherMap API
- Tavily Search API
- Python Dotenv
- Requests

## Installation

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install langchain langchain-community llama-cpp-python python-dotenv requests tavily-python rich
   ```

3. Download the TinyLlama GGUF model and update its path in the code.

4. Create a `.env` file in the project directory:

   ```env
   OPENWEATHER_API_KEY=your_openweather_api_key
   TAVILY_API_KEY=your_tavily_api_key
   

5. Run the project:

   ```bash
   python app.py
   ```

## How It Works
1. The user enters a question about a city.
2. The AI agent determines whether weather information or news is needed.
3. Before calling a tool, the agent asks for human approval.
4. If approved, the selected tool executes and retrieves information.
5. The agent returns the result to the user.

## Example Questions
- What is the weather in Lahore?
- Tell me the latest news in Karachi.
- Get the weather in Islamabad.

## Project Purpose
The purpose of this project is to understand LangChain agents, custom tools, tool calling, middleware, and human-in-the-loop approval using a locally running language model.
