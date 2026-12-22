# FinancialResearcher Crew
An automated multi-agent financial research and analysis pipeline built with CrewAI and powered by Google's Gemini 3.1 Flash Lite. This project streamlines the process of gathering real-time financial data and synthesizing it into structured, actionable reports.

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**Add your `GEMINI_API_KEY` into the `.env` file**

- Modify `src/financial_researcher/config/agents.yaml` to define your agents
- Modify `src/financial_researcher/config/tasks.yaml` to define your tasks
- Modify `src/financial_researcher/crew.py` to add your own logic, tools and specific args
- Modify `src/financial_researcher/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
$ crewai run
```

This command initializes the financial_researcher Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The financial_researcher Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

How It Works
The crew operates using a sequential workflow composed of two specialized AI agents:

Researcher Agent: Equipped with SerperDevTool for live web search, this agent gathers up-to-date market information, company news, and financial metrics relevant to the target topic.

Analyst Agent: Takes the raw findings from the Researcher and performs in-depth analysis to produce a polished, structured Markdown report saved automatically to output/report.md.

# Financial Researcher AI Crew

An automated multi-agent financial research and analysis pipeline built with **CrewAI** and powered by **Google's Gemini 3.1 Flash Lite**. This project streamlines the process of gathering real-time financial data and synthesizing it into structured, actionable reports.

## How It Works

The crew operates using a **sequential workflow** composed of two specialized AI agents:

* **Researcher Agent:** Equipped with `SerperDevTool` for live web search, this agent gathers up-to-date market information, company news, and financial metrics relevant to the target topic.
* **Analyst Agent:** Takes the raw findings from the Researcher and performs in-depth analysis to produce a polished, structured Markdown report saved automatically to `output/report.md`.

## Key Features

* **Live Web Search:** Integrated with Serper for real-time financial and market data retrieval.
* **Fast & Cost-Effective LLM:** Uses `gemini/gemini-3.1-flash-lite` via CrewAI's native `LLM` wrapper for quick, reliable reasoning.
* **YAML-Driven Configuration:** Agent roles, goals, and task instructions are cleanly decoupled via CrewAI's `@CrewBase` decorator.
* **Built-in Observability:** Includes verbose logging and execution tracing (`tracing=True`) for easy debugging and performance monitoring.
* **Automated Reporting:** Outputs final deliverables directly to Markdown (`output/report.md`).

## Tech Stack

* **Framework:** CrewAI (`crewai`, `crewai-tools`)
* **LLM:** Google Gemini (`gemini/gemini-3.1-flash-lite`)
* **Search Tool:** SerperDevTool

## Setup & Prerequisites

Set the following environment variables before running the crew:

* **GEMINI_API_KEY:** Your Google Gemini API key.
* **SERPER_API_KEY:** Your Serper API key for web search.
