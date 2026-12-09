id:: 6b165d50-94a5-4d70-8f88-0fe763416cff

- ## Preface
  - [Agent Skills Quickstart by `agentskills.io`](https://agentskills.io/skill-creation/quickstart)
  - Create your first Agent Skill and see it work with IBM Bob Shell.
- ## Prerequisites
  - The latest IBM Bob Shell is installed on a Mac laptop.
  - (Optional) Use one of your `inference` API key to authenticate Bob Shell in non-interactive sessions.
    - Use the `bob run` subcommand to run Bob Shell non-interactively from the command line.
    - `bob run` requires a valid API key set as the `BOB_API_KEY` environment variable. Interactive SSO or IBMid tokens from `bob chat` are not reused for non-interactive sessions. If `BOB_API_KEY` is not set, `bob run` exits with an authentication error.
  - (Optional) By default, Bob asks for your permission before activating a skill. This gives you control over when specialized workflows are applied. To skip the approval prompt, add `"skill"` to `approval.allowed_permissions` in your `~/.bob/settings/settings.json`:
    - ```
      "approval": {
        "allowed_permissions": ["skill"]
      }
      ```
- ## Create the Skill
  - A skill is a folder containing a `SKILL.md` file. IBM Bob Shell looks for skills in `.bob/skills` by default. Create `~/.bob/skills/roll-dice/SKILL.md`.
    - ````
      ---
      name: roll-dice
      description:
        Roll dice using a random number generator.
        Use when asked to roll a die (d6, d20, etc.), roll dice,
        or generate a random dice roll.
      ---
      
      To roll a die, use the following command that generates a random number from 1
      to the given number of sides:
      
      ```zsh
      echo $((RANDOM % <sides> + 1))
      ```
      
      Replace `<sides>` with the number of sides on the die (e.g., 6 for a standard
      die, 20 for a d20).
      ````
  - That’s it — one file, under 20 lines. Here’s what each part does:
    - `name` — A short identifier for the skill. Must match the folder name.
    - `description` — Tells the agent when to use this skill. This is how the agent decides whether to activate it.
    - The **body** — Instructions the agent follows when the skill activates. Here, the agent is instructed to generate a random number using a terminal command, substituting the number of sides from the user’s request.
- ## Try It Out
  1. Open a new terminal window. Make sure that the working directory is your home directory `~`.
  2. Open Bob Shell's interactive session by: `~ % bob chat`.
    1. You might be asked to sign in on web browser.
  3. In the interactive session, execute `/skills` to confirm the `roll-dice` skill.
  4. Ask "**Roll a d20**". The Bob Shell should activate the skill.
  5. It may ask for permission to activate the `roll-dice` skill:
    - ```
      > roll a d20
      
       ───────────────────────────────────────────────
       Use Skill roll-dice
       ───────────────────────────────────────────────
       → Approve Once
         Approve skill tools for task
         Reject
      
         ↑↓ (1/3)
      
       Wait for input after execution: No (Tab to toggle)
       Press Enter to confirm
      ─────────────────────
      ```
  6. It may ask for permission to run the `echo` command:
    - ```
      ❯ roll a d20
      
       Use Skill roll-dice (completed) 2m 15s
      
       ───────────────────────────────────────────────
       Execute Command
       ───────────────────────────────────────────────
       Command:          echo $((RANDOM % 20 + 1))
       Approve commands:
       ┌────┐
       │echo│
       └────┘
       → Approve Once
         Always Allow Command for task
         Reject
      
         ↑↓ (1/3)
      
       Wait for input after execution: No (Tab to toggle)
       Press Enter to confirm
      ───────────────────────────────────────────────
      ```
  7. After all
    - ```
      ❯ roll a d20
      
       Use Skill roll-dice (completed) 2m 15s
      
       Execute Command (completed, max 30s) 7m 54s
       Command: echo $((RANDOM % 20 + 1))
       11
      
      • 🎲 You rolled an 11 on the d20!
      
       Done · 10m 13s · 0.069 🅞
       ───────────────────────────────────────────────
        ❯   Build Anything, @ for context, / for commands, $ for skills
       ───────────────────────────────────────────────
       Agent Mode · 11.6k / 270.0k (4%) · 0.069 🅞
      ```
    - The user prompt `roll a d20` consumed 0.069 Bob coins.
    - On completion of the prompt,
      - the context window is filled with 11.6k tokens out of 270.0k, and
      - the interactive session has consumed 0.069 Bob coins since the beginning.