id:: 6b0e2b64-8d97-40fb-bb79-c91dd9425840

- ## FEATURE:
  - Pydantic AI agent that has another Pydantic AI agent as a tool.
  - Research Agent for the primary agent and then an email draft Agent for the subagent.
  - CLI to interact with the agent.
  - Gmail for the email draft agent, Brave API for the research agent.
- ## EXAMPLES:
  - In the `examples/` folder, there is a `README.md` for you to read to understand what the example is all about and also how to structure your own `README.md` when you create documentation for the above feature.
    - `examples/cli.py` - use this as a template to create the CLI
    - `examples/agent/` - read through all of the files here to understand best practices for creating Pydantic AI agents that support different providers and LLMs, handling agent dependencies, and adding tools to the agent.
  - Don't copy any of these examples directly, it is for a different project entirely. But use this as inspiration and for best practices.
- ## DOCUMENTATION:
  - Pydantic AI documentation: https://ai.pydantic.dev/
- ## OTHER CONSIDERATIONS:
  - Include a `.env.example`, `README.md` with instructions for setup including how to configure Gmail and Brave.
  - Include the project structure in the `README.md`.
  - Virtual environment has already been set up with the necessary dependencies.
  - Use `python_dotenv` and `load_env()` for environment variables