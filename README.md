# Autonomous Agent Creator (Autogen)

A Python-based agent that can generate new AI agents from a template using the Autogen Core and Autogen Agentchat frameworks. The Creator agent receives a Python template, generates a new agent class with unique characteristics, writes it to a file, dynamically loads it, and registers it with the runtime for autonomous operation.

---

## Features
- Receives a Python agent template and generates a new agent class with a unique system message
- Writes the new agent code to a file and dynamically loads it as a module
- Registers the new agent with the runtime for autonomous operation
- Uses OpenAI (or compatible) LLMs for creative agent generation
- Fully asynchronous, event-driven design

---

## Architecture Diagram

```mermaid
flowchart TD
    A["User/Trigger"] --> B["Creator Agent (RoutedAgent)"]
    B --> C["LLM (OpenAIChatCompletionClient)"]
    C --> D["Generate New Agent Code"]
    D --> E["Write to File & Import Module"]
    E --> F["Register Agent with Runtime"]
    F --> G["New Agent is Live"]
    G --> H["Interact with New Agent"]
```

---

## Requirements
- Python 3.8+
- [autogen-core](https://github.com/microsoft/autogen)
- [autogen-agentchat](https://github.com/microsoft/autogen)
- [openai](https://pypi.org/project/openai/) or compatible LLM client

Install dependencies:
```bash
pip install autogen-core autogen-agentchat openai
```

---

## Usage

1. Ensure all dependencies are installed (see above).
2. Place your agent template as `agent.py` in the same directory.
3. Run the Creator agent script:
   ```bash
   python creator_original.py
   ```
4. The Creator agent will generate a new agent, write it to a file, register it, and interact with it.

---

## Notes
- The Creator agent ensures each new agent has a unique system message and characteristics.
- All new agents must inherit from `RoutedAgent` and follow the required class structure.
- The system is designed for extensibility and experimentation with autonomous agent creation.

---

## License
MIT License
