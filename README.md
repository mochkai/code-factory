# code-factory

A self-hosted team of coding agents: define roles once, hire agents from them into each project. Each agent has a name, a role and a switchable model (Claude or Codex, via subscription or API key), takes tasks from a built-in board synced with GitHub issues, and works in its own persistent workspace, in a hardened container that stays warm while it has work and stops when idle, through plan, code, test, review and a pull request. Built in TypeScript with a Next.js dashboard; runs with docker compose locally and deploys to a cloud VM.

**Status: early development.** See [docs/plan.md](docs/plan.md) for the design and milestones.

The agent instructions it uses live in a separate repo, [mochkai/agents](https://github.com/mochkai/agents), and skills come from [mochkai/skills](https://github.com/mochkai/skills).
