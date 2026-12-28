# LangGraph MCP AI Agent

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain)
![LangGraph](https://img.shields.io/badge/LangGraph-005571?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-121212?style=for-the-badge)

An AI-powered conversational agent integrating LangGraph, LangChain and Model Context Protocol (MCP) to interact with external tools and retrieve contextual information.

## Overview

This project demonstrates how AI agents can interact with external services through MCP servers.

The application provides a conversational command-line interface through which users can retrieve technical documentation and explore the Metropolitan Museum of Art collection using natural language.

## Key Features

- Natural language interaction
- AI-powered tool selection
- Multiple MCP server integration
- Asynchronous execution
- Technical documentation retrieval
- Museum collection exploration
- Interactive command-line interface

## System Architecture

```mermaid
flowchart TD
    U["User"] <--> CLI["Command Line Interface"]

    subgraph Application["Application Layer"]
        CLI <--> AG["LangGraph AI Agent"]
        AG <--> LLM["Large Language Model"]
        AG <--> TC["Tool Selection"]
    end

    subgraph Integration["MCP Integration Layer"]
        TC <--> AD["LangChain MCP Adapters"]
        AD <--> MC["MCP Client"]
    end

    subgraph Services["External MCP Servers"]
        MC <--> C7["Context7 MCP Server"]
        MC <--> MET["Museum MCP Server"]
    end

    subgraph Data["External Data Sources"]
        C7 <--> DOC["Library Documentation"]
        MET <--> ART["Met Museum Collection"]
    end

    style U fill:#0f172a,color:#fff
    style CLI fill:#334155,color:#fff
    style AG fill:#2563eb,color:#fff
    style LLM fill:#7c3aed,color:#fff
    style TC fill:#7c3aed,color:#fff
    style AD fill:#0891b2,color:#fff
    style MC fill:#0891b2,color:#fff
    style C7 fill:#059669,color:#fff
    style MET fill:#059669,color:#fff
    style DOC fill:#ea580c,color:#fff
    style ART fill:#ea580c,color:#fff
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| LangGraph | Agent orchestration |
| LangChain | LLM integration |
| MCP | External tool communication |
| LangChain MCP Adapters | MCP tool integration |
| AsyncIO | Asynchronous execution |
| Context7 | Documentation retrieval |
| Met Museum | Artwork exploration |

## Agent Execution Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Initialize AI Agent]
    B --> C[Connect MCP Servers]
    C --> D[Discover Available Tools]
    D --> E[Receive User Query]
    E --> F[LLM Processing]
    F --> G{Tool Required?}
    G -->|Yes| H[Select MCP Tool]
    H --> I[Execute Tool]
    I --> J[Return Tool Results]
    J --> F
    G -->|No| K[Generate Final Response]
    K --> L[Display Response]
    L --> M{Continue?}
    M -->|Yes| E
    M -->|No| N([Exit])

    style A fill:#059669,color:#fff
    style F fill:#2563eb,color:#fff
    style G fill:#7c3aed,color:#fff
    style I fill:#0891b2,color:#fff
    style N fill:#dc2626,color:#fff
```

## Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as AI Agent
    participant L as LLM
    participant M as MCP Client
    participant S as MCP Server

    U->>A: Submit natural language query
    A->>L: Process query and available tools
    L-->>A: Request tool execution
    A->>M: Invoke selected tool
    M->>S: Send MCP request
    S-->>M: Return tool results
    M-->>A: Provide retrieved information
    A->>L: Generate contextual response
    L-->>A: Final answer
    A-->>U: Display response
```

## Project Structure

| File | Description |
|---|---|
| main.py | Main application and agent logic |
| requirements.txt | Project dependencies |
| .gitignore | Excluded files and directories |
| README.md | Project documentation |

## Installation

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Credentials

Configure the model provider credentials and MCP server settings required by main.py.

### Run Application

```bash
python main.py
```

## Example Queries

### Technical Documentation

- How do I implement authentication in FastAPI?
- Explain React hooks with examples.
- How do I create a LangGraph agent?

### Museum Collection

- Find paintings by Vincent van Gogh.
- Search for ancient Egyptian artifacts.
- Explore Japanese artwork collections.

## Future Enhancements

- [ ] Streamlit web interface
- [ ] Persistent conversation memory
- [ ] Additional MCP server integrations
- [ ] Docker containerization
- [ ] REST API integration
- [ ] Agent performance monitoring
- [ ] Multi-agent orchestration

## Learning Outcomes

- Agentic AI application development
- Model Context Protocol integration
- LLM-based tool selection
- Asynchronous Python programming
- External knowledge retrieval
- AI agent workflow orchestration

## Acknowledgements

Developed as part of the Skills Network learning lab on building MCP applications.

## Author

Anuksha K
M.tech Data Science 

Artificial Intelligence & Data Science
