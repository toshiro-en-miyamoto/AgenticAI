id:: 6b0d54fb-8c6d-45ae-8567-dc36b02ade92

- ## Preface
  - [Context Engineering Template](https://github.com/coleam00/context-engineering-intro). Cole Medin. Last update Feb 13, 2026.
  - A comprehensive template for getting started with Context Engineering - the discipline of engineering context for AI coding assistants so they have the information necessary to get the job done end to end.
- ## What is Context Engineering?
  - Context Engineering represents a paradigm shift from traditional prompt engineering:
  - ### Prompt Engineering vs Context Engineering
    - **Prompt Engineering**
      - Focuses on clever wording and specific phrasing
      - Limited to how you phrase a task
      - Like giving someone a sticky note
    - **Context Engineering**
      - A complete system for providing comprehensive context
      - Includes documentation, examples, rules, patterns, and validation
      - Like writing a full screenplay with all the details
  - ### Why Context Engineering Matters
    - **Reduces AI Failures**: Most agent failures aren't model failures - they're context failures
    - **Ensures Consistency**: AI follows your project patterns and conventions
    - **Enables Complex Features**: AI can handle multi-step implementations with proper context
    - **Self-Correcting**: Validation loops allow AI to fix its own mistakes
- ## Template Structure
  - ```
    context-engineering-intro/
    ├── .claude/
    │   ├── commands/
    │   │   ├── generate-prp.md         # Generates comprehensive PRPs
    │   │   └── execute-prp.md          # Executes PRPs to implement features
    │   └── settings.local.json         # Claude Code permissions
    ├── PRPs/
    │   ├── templates/
    │   │   └── prp_base.md             # Base template for PRPs
    │   └── EXAMPLE_multi_agent_prp.md  # Example of a complete PRP
    ├── examples/                       # Your code examples (critical!)
    ├── CLAUDE.md                       # Global rules for AI assistant
    ├── INITIAL.md                      # Template for feature requests
    ├── INITIAL_EXAMPLE.md              # Example feature request
    └── README.md                       # This file
    ```
  - This template doesn't focus on RAG and tools with context engineering because I have a LOT more in store for that soon. ;)
- ## Step-byStep Guide
  - ### Set Up Global Rules (`CLAUDE.md`)
    - The `CLAUDE.md` file contains project-wide rules that the AI assistant will follow in every conversation. The template includes:
      - **Project awareness**: Reading planning docs, checking tasks
      - **Code structure**: File size limits, module organization
      - **Testing requirements**: Unit test patterns, coverage expectations
      - **Style conventions**: Language preferences, formatting rules
      - **Documentation standards**: Docstring formats, commenting practices
    - You can use the provided template [[Cole Medin CLAUDEmd Template]] as-is or customize it for your project.
  - ### Create Your Initial Feature Request
    - Edit `INITIAL.md` to describe what you want to build:
      - ```
        ## FEATURE:
        [Describe what you want to build - be specific about functionality and requirements]
        
        ## EXAMPLES:
        [List any example files in the examples/ folder and explain how they should be used]
        
        ## DOCUMENTATION:
        [Include links to relevant documentation, APIs, or MCP server resources]
        
        ## OTHER CONSIDERATIONS:
        [Mention any gotchas, specific requirements, or things AI assistants commonly miss]
        ```
    - See [[Cole Medin INITIAL_EXAMPLE]] for a complete example.
  - ### Generate the PRP
    - PRPs (Product Requirements Prompts) are comprehensive implementation blueprints that include:
      - Complete context and documentation
      - Implementation steps with validation
      - Error handling patterns
      - Test requirements
    - They are similar to PRDs (Product Requirements Documents) but are crafted more specifically to instruct an AI coding assistant.
    - Run in Claude Code:
      - ```
        /generate-prp INITIAL.md
        ```
    - The `$ARGUMENTS` variable in these commands receives whatever you pass after the command name (e.g., `INITIAL.md` or `PRPs/your-feature.md`). This command will:
      - Read your feature request
      - Research the codebase for patterns
      - Search for relevant documentation
      - Create a comprehensive PRP in `PRPs/your-feature-name.md`
    - See [[Cole Medin generate-prp]] for a complete example.
  - ### Execute the PRP
    - Once generated, execute the RPR to implement your feature:
      - ```
        /execute-prp PRPs/your-feature-name.md
        ```
    - The AI coding assistant will:
      1. Read all context from the PRP
      2. Create a detailed implementation plan
      3. Execute each step with validation
      4. Run tests and fix any issues
      5. Ensure all success criteria are met
    - See [[Cole Medin execute-prp]] for a complete example.
- ## The RPR Workflow
  - ### How `/generate-prp` Works
    1. Research Phase
      - Analyzes your codebase for patterns
      - Searches for similar implementations
      - Identifies conventions to follow
    2. Documentation Gathering
      - Fetches relevant API docs
      - Includes library documentation
      - Adds gotchas and quirks
    3. Blueprint Creation
      - Creates step-by-step implementation plan
      - Includes validation gates
      - Adds test requirements
    4. Quality Check
      - Scores confidence level (1-10)
      - Ensures all context is included
  - ### How `/execute-prp` Works
    1. **Load Context**: Reads the entire PRP
    2. **Plan**: Creates detailed task list using TodoWrite
    3. **Execute**: Implements each component
    4. **Validate**: Runs tests and linting
    5. **Iterate**: Fixes any issues found
    6. **Complete**: Ensures all requirements met
- ## Using Examples Effectively
  - The `examples/` folder is critical for success. AI coding assistants perform much better when they can see patterns to follow.
  - What to Include in Examples
    1. Code Structure Patterns
      - How you organize modules
      - Import conventions
      - Class/function patterns
    2. Testing Patterns
      - Test file structure
      - Mocking approaches
      - Assertion styles
    3. Integration Patterns
      - API client implementations
      - Database connections
      - Authentication flows
    4. CLI Patterns
      - Argument parsing
      - Output formatting
      - Error handling
  - ### Example Structure
    - ```
      examples/
      ├── README.md           # Explains what each example demonstrates
      ├── cli.py              # CLI implementation pattern
      ├── agent/              # Agent architecture patterns
      │   ├── agent.py          # Agent creation pattern
      │   ├── tools.py          # Tool implementation pattern
      │   └── providers.py      # Multi-provider pattern
      └── tests/              # Testing patterns
          ├── test_agent.py     # Unit test patterns
          └── conftest.py       # Pytest configuration
      ```
- ## Best Practices
  - 1. Be Explicit in INITIAL.md
    - Don't assume the AI knows your preferences
    - Include specific requirements and constraints
    - Reference examples liberally
  - 2. Provide Comprehensive Examples
    - More examples = better implementations
    - Show both what to do AND what not to do
    - Include error handling patterns
  - 3. Use Validation Gates
    - PRPs include test commands that must pass
    - AI will iterate until all validations succeed
    - This ensures working code on first try
  - 4. Leverage Documentation
    - Include official API docs
    - Add MCP server resources
    - Reference specific documentation sections
  - 5. Customize CLAUDE.md
    - Add your conventions
    - Include project-specific rules
    - Define coding standards
- ## Ultimate Validation Command
  - Ref: [Validation in the Template](https://github.com/coleam00/context-engineering-intro/tree/main/validation)
  - One command to analyze your codebase and generate a comprehensive validation workflow.
  - ### Quick Start
    - #### 1. Generate Your Validation Command
      - ```
        /ultimate_validate_command
        ```
      - This analyzes your codebase and creates `.claude/commands/validate.md` tailored to your project.
    - #### 2. Run Complete Validation
      - ```
        /validate
        ```
      - This runs all validation: linting, type checking, style checking, unit tests, and comprehensive end-to-end testing.
  - ### What It Does
    - Analyzes Your Codebase
      - Detects what validation tools you already have (ESLint, `ruff`, `mypy`, `prettier`, etc.)
      - Finds your test setup (`pytest`, `jest`, Playwright, etc.)
      - Understands your application architecture (routes, endpoints, database schema)
      - Examines existing test patterns and CI/CD configs
    - Creates a validation command (`validate.md`) with phases:
      1. **Linting** - Using your configured linter
      2. **Type Checking** - Using your configured type checker
      3. **Style Checking** - Using your configured formatter
      4. **Unit Testing** - Running your existing unit tests
      5. **End-to-End Testing** - THIS IS THE KEY PART
  - ### The E2E Testing Magic
    - The generated E2E tests are designed to be SO comprehensive that you don't need to manually test.
    - #### For Frontend Apps
      - Uses Playwright to:
        - Test **every** user flow (registration, login, CRUD operations)
        - Interact with forms, buttons, navigation
        - Verify data persistence and UI updates
        - Test error states and validation
        - Cover all routes and features
    - #### For Backend Apps
      - Uses Docker and custom scripts to:
        - Spin up full stack in containers
        - Test all API endpoints with real requests
        - Interact directly with database to verify data
        - Test complete workflows (auth → data operations → verification)
        - Create test utilities or API endpoints if needed
    - #### For Full-Stack Apps
      - Tests complete flows from UI through API to database
      - Verifies data consistency across all layers
      - Simulates real user behavior end-to-end
  - ### Key Philosophy
    - **If `/validate` passes, your app works.**
    - The E2E testing is creative and thorough enough that manual testing becomes unnecessary. It tests the application exactly how a real user would interact with it.
  - ### Example
    - For a React + FastAPI app, the generated command might:
      1. Run ESLint, TypeScript check, Prettier
      2. Run pytest and Jest
      3. E2E:
        - Use Playwright to test user registration → login → creating items → editing → deleting
        - Spin up Docker containers for backend
        - Use `curl` to test all API endpoints
        - Query database directly to verify data integrity
        - Test error handling, permissions, validation
    - **Result**: Complete confidence that everything works.
  - ### How It's Different
    - Traditional testing:
      - ❌ Unit tests in isolation
      - ❌ Manual E2E testing
      - ❌ Gaps in coverage
      - ❌ Time-consuming
    - This approach:
      - ✅ Automated everything
      - ✅ Tests like a real user
      - ✅ Comprehensive E2E coverage
      - ✅ One command to validate all