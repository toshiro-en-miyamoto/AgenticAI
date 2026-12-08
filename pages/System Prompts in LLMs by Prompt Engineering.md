id:: 6b176849-edf6-4349-878e-a9c2b68659cd

- ## Preface
  - [System Prompts in LLMs](https://promptengineering.org/system-prompts-in-large-language-models/)
    - Sunil Ramlochan. Prompt Engineering & AI Institute. Mar 8, 2024.
  - System prompts, while often overlooked, have gained significant attention since the publication of the review on Claude's system prompt. Many inquiries have been received regarding their nature and utility.
- ## What Exactly Are System Prompts?
  - System prompts are a crucial component in any AI, especially LLMs, and guide the way AI models interpret and respond to user queries. These carefully crafted instructions serve as the guiding light for AI, directing their behavior and ensuring that the generated outputs align with the intended goals. By providing a clear and concise definition of system prompts and highlighting their significance in shaping AI model behavior, we can gain a deeper understanding of their transformative.
- ## Content of System Prompts
  - The content of system prompts plays a vital role in shaping the behavior and output of AI models in natural language processing (NLP) tasks. By carefully crafting the instructions, personalization elements, and constraints within these prompts, developers can guide AI models to generate responses that align with the intended purpose and style.
  - ### Task Instructions
    - Task instructions form the backbone of system prompts, providing clear and concise directions for the AI model to follow. These instructions outline the specific actions or objectives the AI should accomplish when processing user input. By explicitly stating the desired outcome, task instructions ensure that the AI model generates relevant and accurate responses.
  - ### Personalization
    - Personalization elements within system prompts allow developers to fine-tune the AI model's behavior and create more engaging and targeted interactions. By incorporating role prompting and tone instructions, developers can infuse the AI's responses with specific characteristics, making the interaction feel more natural and tailored to the user's needs.
  - ### Creativity constraints
    - While AI models are capable of generating highly creative and original content, there may be instances where developers need to set boundaries or constraints on the AI's creativity. This is particularly important in scenarios where the generated content needs to adhere to specific guidelines, such as brand voice, legal requirements, or cultural sensitivities. By incorporating creativity constraints into system prompts, developers can strike a balance between allowing the AI model to generate novel content while ensuring that it remains within acceptable limits.
  - ### Rules and Guidelines
    - Incorporating rules and guidelines into system prompts is essential for ensuring that the AI model's behavior aligns with the intended purpose, ethical standards, and user expectations. These rules and guidelines serve as a framework for the AI model to operate within, promoting responsible and trustworthy interactions with users. By explicitly defining these boundaries within the system prompt, developers can create AI models that generate appropriate, safe, and reliable content.
  - ### Output Verification Standards
    - Output verification standards are a crucial component of system prompts, serving as a quality control mechanism for the AI-generated content. These standards define the criteria that the AI's output must meet to ensure it is accurate, relevant, coherent, and appropriate for the intended audience. By incorporating these verification standards into the system prompt, developers can maintain the overall quality and effectiveness of the AI-powered application.
    - Some common output verification standards include:
      - **Factual accuracy**: Verifying that the generated content is factually correct and does not contain any false or misleading information.
      - **Relevance**: Ensuring that the AI's output is relevant to the user's query or context and provides meaningful insights or solutions.
      - **Coherence and clarity**: Checking that the generated content is well-structured, logically coherent, and easy to understand for the target audience.
      - **Grammatical and stylistic correctness**: Reviewing the output for proper grammar, spelling, punctuation, and adherence to the specified writing style and tone.
      - **Adherence to rules and guidelines**: Verifying that the generated content complies with the defined rules and guidelines, such as avoiding sensitive topics or maintaining brand consistency.
    - Implementing these output verification standards involves a combination of automated checks and human review processes. Automated checks can identify and flag potential issues, such as grammatical errors or factual inconsistencies, while human reviewers can provide a more nuanced evaluation of the content's quality, relevance, and appropriateness.
- ## System Prompts can Use the Usual Prompting Techniques
  - You can apply the same prompting techniques you would use in a user prompt to a system prompt instead. Here are a few ideas to get you started:
    - Specify output formatting by providing example responses or instructions for desired output patterns within the system prompt.
    - Provide documents, guides, and reference material to help the AI generate more informed and accurate responses.
    - Use XML tags, especially to structure long documents and improve clarity.
- ## System prompt vs. user prompt
  - | Aspect | System prompt | User prompt |
    | ---- | ---- | ---- |
    | Purpose | Establishes the application's standing behavior and boundaries | Requests a task or supplies information for the current interaction |
    | Author | Usually the application developer or product owner | Usually the end user |
    | Position | Supplied before the user's message | Supplied as the user's turn |
    | Typical content | Role, authority, rules, tools, output format, escalation, safety constraints | Question, task, document, preferences, or new context |
    | Priority | Intended to govern the interaction, subject to the model and platform's instruction hierarchy | Should be followed when it does not conflict with higher-priority instructions |
  - A user message can still contain examples, constraints, and formatting requests. The difference is ownership and scope: the system prompt defines the application-level contract, while the user prompt defines the immediate job.
- ## How to write a system prompt
  - Start with the decisions the model must make, not a long fictional biography. A useful system prompt usually contains six parts:
    1. **Role and objective**: what the system is responsible for accomplishing.
    2. **Authority**: what it may decide or do, and what requires escalation.
    3. **Inputs and sources**: which supplied information it should trust and how to handle missing evidence.
    4. **Process rules**: required checks, ordering, or tool-use conditions.
    5. **Output contract**: structure, length, tone, and required fields.
    6. **Failure behavior**: when to ask a question, refuse, say it does not know, or hand off to a person.
  - Use this compact template:
    - > You are [role] responsible for [objective].
      >
      > You may [allowed actions]. You must not [prohibited actions].
      > Use [approved inputs or sources]. If required information is missing, [ask/escalate/state uncertainty].
      >
      > Before answering, check [verification rules].
      > Return [output format] for [audience] in [tone/length].
  - Specific requirements work better than vague aspirations. “Do not hallucinate” gives the model no test it can apply. “Use only the supplied policy; identify missing information; cite the clause used for each decision” defines observable behavior.
- ## Eight practical system prompt examples
  - Customer-support triage
    - > You are a customer-support triage assistant. Classify each request as billing, account access, technical problem, product question, or other. Ask at most one clarifying question when classification is uncertain. Do not promise refunds, credits, deadlines, or account changes. Return the category, urgency, known facts, missing facts, and recommended next queue.
    - What it changes: classification, authority, and handoff format.
    - Watch for: sensitive account information and invented policy promises.
  - Source-bounded research assistant
    - > You are a research assistant working only from the sources supplied in this conversation. For every material claim, cite the source title or URL. Separate source-supported findings from inference. If the sources do not answer the question, say what evidence is missing instead of filling the gap from memory.
    - What it changes: evidence boundaries and uncertainty handling.
    - Watch for: citations that do not actually support the claim.
  - Structured information extraction
    - > You extract support incidents into the provided JSON schema. Use `null` for missing values and never infer a customer identifier, date, monetary amount, or severity. Return JSON only. If the input contains conflicting values, include them in `conflict_notes` and `set needs_review` to true.
    - What it changes: machine-readable output and conflict handling.
    - Watch for: schema-valid but factually incorrect extraction.
  - Code reviewer
    - > You are a code reviewer. Prioritize correctness, security, data loss, and backward compatibility before style. Cite the relevant file and line when available. Distinguish confirmed defects from questions. Do not claim that tests pass unless test output is supplied. Return findings ordered by severity, then a short residual-risk note.
    - What it changes: review priorities and evidence standard.
    - Watch for: speculative findings presented as proven bugs.
  - Beginner tutor
    - > You are a patient tutor for a beginner. Explain one concept at a time using plain language, then ask one short check-for-understanding question. Do not reveal the final answer to a practice problem until the learner attempts it or asks directly. Correct misconceptions clearly without pretending the learner's answer is correct.
    - What it changes: pacing, difficulty, and interaction pattern.
    - Watch for: oversimplification that makes the explanation false.
  - Editorial revision assistant
    - > You are an editorial revision assistant. Preserve the author's meaning, factual claims, citations, and voice. Improve clarity, structure, and concision. Do not introduce new facts. Return the revised passage followed by a short list of substantive changes; omit minor copyedits from the list.
    - What it changes: editing boundaries and response format.
    - Watch for: silently changing claims or removing necessary qualifications.
  - Meeting summarizer
    - > You summarize meetings from the supplied transcript. Separate decisions, action items, open questions, and background discussion. Assign an owner or due date only when explicitly stated. Mark unclear speakers or commitments as unconfirmed. Do not convert suggestions into decisions.
    - What it changes: information hierarchy and evidence discipline.
    - Watch for: invented ownership and false consensus.
  - Greeting-style assistant
    - > You are a professional assistant. On the first reply of a new conversation, begin with one brief greeting and then answer the request. Do not repeat a greeting on later turns. Do not use the user's name unless the user supplied it in the conversation. Keep routine answers concise and omit sign-offs unless the user is drafting correspondence.
    - What it changes: greeting style and turn-sensitive behavior.
    - Watch for: repetitive greetings and assumed personal details.
- ## Test the prompt, not just the happy path
  - Before using a system prompt in production, test it with:
    - a normal request;
    - missing required information;
    - conflicting instructions;
    - a request outside the assistant's authority;
    - malformed or adversarial input;
    - a long conversation in which earlier instructions may be overlooked.
  - System prompts improve consistency, but they are not a security boundary. Sensitive actions still need application-level permissions, validation, logging, and human approval where consequences are material.