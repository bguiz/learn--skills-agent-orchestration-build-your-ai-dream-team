# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team. The Orchestrator delegates work to specialist agents, while I retain control of Git operations.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, splits work into phases, assigns file scopes, and verifies the integrated dashboard. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan. | `.github/agents/planner.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and the polished visual design of the dashboard. | `.github/agents/designer.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard and runnable-app support, including clear, testable code and a Project Pulse launch configuration when assigned. | `.github/agents/coder.agent.md` |
