# Fulcrum AI: A Market Analysis Agent with Databricks Lakehouse

## Overview

This project implements an autonomous AI agent, "Fulcrum AI," designed to provide comprehensive market analysis for copper futures. The agent leverages a multi-tool architecture built with **LangChain** and **LangGraph**, running on the **Databricks** platform. It demonstrates proficiency in combining external APIs with internal, large-scale data stored in the Databricks Lakehouse.

## Features

- **Multi-Source Data Fusion:** The agent gathers data from three distinct sources:
    1.  **Databricks Lakehouse:** Performs historical price analysis (average, volatility, range) on a 5-year dataset using Spark SQL on a Delta table.
    2.  **Yahoo Finance API:** Fetches real-time market price and trading volume.
    3.  **U.S. EIA API:** Analyzes trends in industrial energy costs, a key driver for copper production.
- **Autonomous Reasoning:** Built with **LangGraph**, the agent can intelligently choose which tool to use, execute it, and decide on the next step until it has gathered enough information to answer the user's query.
- **Secure and Scalable:** All API keys are securely managed using **Databricks Secrets**. The architecture is built on a platform designed for massive scalability.
- **Structured Reporting:** The agent's final output is a detailed report that explicitly states which tools were called, the sources of the data, and the information retrieved, providing a transparent and trustworthy analysis.

## Architecture



The agent operates as a state machine controlled by LangGraph:
1.  The **LLM (Groq Llama 3.1)** decides which tool to use based on the user's prompt.
2.  The **ToolNode** executes the chosen tool (e.g., querying the Lakehouse or calling an API).
3.  The result is added to the agent's **state**.
4.  The cycle repeats until the LLM determines it has enough information.
5.  A final **formatter node** compiles all the gathered data into a structured report.

## Setup and Installation

To run this project in your own Databricks workspace:

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/fulcrum-ai-agent.git](https://github.com/your-username/fulcrum-ai-agent.git)
    cd fulcrum-ai-agent
    ```
2.  **Set Up Databricks Secrets:**
    This project requires API keys for Groq and the EIA. Store these securely using Databricks Secrets.
    - Create a secret scope named `api-keys`.
    - Add two secrets to this scope:
        - `groq-api-key`: Your Groq API key.
        - `eia-api-key`: Your EIA API key.

3.  **Install Libraries:**
    Attach a cluster to the notebook and run the following command in a cell to install the required libraries:
    ```python
    %pip install -r ../requirements.txt
    ```
4.  **Run the Notebook:**
    Open the `notebooks/Market_Analysis_Agent.ipynb` notebook.
    - Run the first cell to create the `default.copper_prices` Delta table.
    - Run the subsequent cells to define and execute the agent.

## Usage

Once the agent is compiled, you can ask it complex questions about the copper market.

```python
from langchain_core.messages import HumanMessage
from IPython.display import Markdown

# Define the input for the agent
inputs = {"messages": [HumanMessage(content="Market conditions for copper seem uncertain. Based on historical trends, live data, and energy costs, should our company buy now or wait?")]}

# Run the graph
final_state = app.invoke(inputs)

# Display the final, formatted report
Markdown(final_state["final_response"])
```

## Demo

The agent autonomously determines which data sources to query based on the user's question. Below is an example of the agent in action:

### Data Sources Fetched

![Agent Sources Fetched](demo_images/agent_sources_fetched.png)

The agent calls all three tools to gather comprehensive data from the Databricks Lakehouse, Yahoo Finance API, and EIA API.

### Final Agent Response

![Agent Response](demo_images/agent_response.png)

The agent synthesizes the data from all sources into a structured report with explicit source attribution and a data-driven recommendation.