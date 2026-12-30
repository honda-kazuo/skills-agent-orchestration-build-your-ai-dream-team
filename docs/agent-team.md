# Agent team

I will build Mona's Project Pulse dashboard with a coordinated custom agent team from GitHub Copilot CLI in a Codespace.

- **Orchestrator** - **Claude Opus 5.5 (copilot)**. Coordinates the specialist agents, converts the Planner's work into phases, assigns non-overlapping file scopes, and verifies the integrated dashboard. Its definition is at `.github/agents/orchestrator.agent.md`.
- **Planner** - **Claude Opus 5.5 (copilot)**. Researches the repository and requirements, identifies dependencies and edge cases, and produces implementation steps and validation expectations. It does not write code. Its definition is at `.github/agents/planner.agent.md`.
- **Coder** - **GPT-5.5 (copilot)**. Implements the dashboard code and required runnable-app support, including testable logic and an appropriate launch configuration. Its definition is at `.github/agents/coder.agent.md`.
- **Designer** - **Gemini 3.7 Flash (copilot)**. Defines the UI/UX, accessibility, visual hierarchy, responsive behavior, and polished Project Pulse styling. Its definition is at `.github/agents/designer.agent.md`.
