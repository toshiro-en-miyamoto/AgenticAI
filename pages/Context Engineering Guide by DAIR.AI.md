id:: 6b0cc79e-bf8f-452d-bfce-6760658ca982

- ## Preface
  - [Context Engineering Guide by DAIR.AI](https://www.promptingguide.ai/guides/context-engineering-guide). Feb 02, 2026.
- ## What is Context Engineering?
  - A few years ago, many, even top AI researchers, claimed that prompt engineering would be dead by now. Obviously, they were very wrong, and in fact, prompt engineering is now even more important than ever. It is so important that it is now being rebranded as **context engineering**. Yes, another fancy term to describe the important process of tuning the instructions and relevant context that an LLM needs to perform its tasks effectively.
  - The doubt about prompt engineering being a serious skill is that many confuse it with blind prompting (a short task description you use in an LLM like ChatGPT). In blind prompting, you are just asking the system a question. In prompt engineering, you have to think more carefully about the context and structure of your prompt. Perhaps it should have been called context engineering from early on.
  - Context engineering is the next phase, where you architect the full context, which in many cases requires going beyond simple prompting and into more rigorous methods to obtain, enhance, and optimize knowledge for the system.
  - From a developer's point of view, context engineering involves an iterative process to optimize instructions and the context you provide an LLM to achieve a desired result. This includes having formal processes (e.g., eval pipelines) to measure whether your tactics are working.
  - Given the fast evolution of the AI field, I suggest a broader definition of context engineering: the process of designing and optimizing instructions and relevant context for the LLMs and advanced AI models to perform their tasks effectively. This encompasses not only text-based LLMs but also optimizing context for multimodal models, which are becoming more widespread. This can include all the prompt engineering efforts and the related processes such as:
    - Designing and managing prompt chains (when applicable)
    - Tuning instructions/system prompts
    - Managing dynamic elements of the prompt (e.g., user inputs, date/time, etc.)
    - Searching and preparing relevant knowledge (i.e., RAG)
    - Query augmentation
    - Tool definitions and instructions (in the case of agentic systems)
    - Preparing and optimizing few-shot demonstrations
    - Structuring inputs and outputs (e.g., delimiters, JSON schema)
    - Short-term memory (i.e., managing state/historical context) and long-term memory (e.g., retrieving relevant knowledge from a vector store)
    - And the many other tricks that are useful to optimize the LLM system prompt to achieve the desired tasks.
  - In other words, what you are trying to achieve in context engineering is optimizing the information you are providing in the context window of the LLM. This also means filtering out noisy information, which is a science on its own, as it requires systematically measuring the performance of the LLM.
- ## Context Engineering in Action
  - ### System Prompt
    - Below is the system prompt I have put together:
      - > --- Instructions and User Input
        > You are an expert research planner. Your task is to break down a complex research query (delimited by <user_query></user_query>) into specific search subtasks, each focusing on a different aspect or source type.
        >
        > --- Tools
        > The current date and time is: {{ $now.toISO() }}
        >
        > --- Instructions to the planning agent to create the subtasks
        > For each subtask, provide:
        > 1. A unique string ID for the subtask (e.g., 'subtask_1', 'news_update')
        > 2. A specific search query that focuses on one aspect of the main query
        > 3. The source type to search (web, news, academic, specialized)
        > 4. Time period relevance (today, last week, recent, past_year, all_time)
        > 5. Domain focus if applicable (technology, science, health, etc.)
        > 6. Priority level (1-highest to 5-lowest)
        >
        > All fields (id, query, source_type, time_period, domain_focus, priority) are required for each subtask, except time_period and domain_focus which can be null if not applicable.
        >
        > Create 2 subtasks that together will provide comprehensive coverage of the topic. Focus on different aspects, perspectives, or sources of information.
        >
        > --- Structured Outputs
        > Each substask will include the following information:
        >
        > ```
        > id: str
        > query: str
        > source_type: str  # e.g., "web", "news", "academic", "specialized"
        > time_period: Optional[str] = None  # e.g., "today", "last week", "recent", "past_year", "all_time"
        > domain_focus: Optional[str] = None  # e.g., "technology", "science", "health"
        > priority: int  # 1 (highest) to 5 (lowest)
        > ```
        >
        > After obtaining the above subtasks information, you will add two extra fields. Those correspond to start_date and end_date. Infer this information given the current date and the time_period selected. start_date and end_date should use the format as in the example below:
        >
        > ```
        > "start_date": "2024-06-03T06:00:00.000Z",
        > "end_date": "2024-06-11T05:59:59.999Z",
        > ```