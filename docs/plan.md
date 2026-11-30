# code-factory: design plan

Status: v3 draft (revised after architecture/security and scope/UX reviews), 2026-11-29. It replaces v2, which was a Python/LangGraph design built around a pipeline. v3 keeps v2's sandbox and push-safety rules, and changes the product model and the stack.

## Purpose
code-factory is a self-hosted tool for building a team of coding agents for each project. You define **roles** once (Builder, Reviewer, Docs, …) and reuse them across every project. You then **hire** agents into a project from those roles. Each agent has a name, a role and a model you can change, and it stays in its project. It keeps a persistent workspace there and works through that project's board, which syncs with GitHub, one task at a time. Each step runs in a clean container on top of that workspace. If an agent is busy, its tasks wait. You can turn on **Auto** for an agent so it picks up its next task on its own.

## What changed from v2, and why
| | v2 | v3 |
|---|---|---|
| Mental model | A pipeline that runs tasks | **Global role library**, and a **team of agents hired into each project** that you assign tasks to |
| Stack | Python, LangGraph | **TypeScript end to end**: Next.js, Node worker, Drizzle |
| Orchestration | A LangGraph graph | **An explicit state machine in Postgres, with pg-boss for step jobs.** The agent SDKs already run the agent loop, so a graph framework would only add a layer. |
| Main UI | CLI and API, with a dashboard later | **Web dashboard first**, plus a small CLI |
| Tasks | Its own queue, with each task tied to a GitHub issue | **Its own board as the source of truth**, kept in sync with GitHub issues and PRs |
| Autonomy | A global on-demand/autonomous switch | **One per-agent setting**: Manual or Auto |
| Auth | Subscriptions | **Set per provider**: subscription login *or* API key, switchable anytime |
| Order | Hardening first | **A working PR first** (the walking skeleton), with hardening before Auto or untrusted repos |

Lessons from CodeDen:
- An agent must be a worker you can come back to, not a new session for every task.
- Autonomy is **one** setting, set in **one** place, and the UI explains it.
- Changing an agent's model never asks you to hand off or start a new session.
- Navigation stays small, and first-run setup guides you.

## Core concepts
- **Role:** a global, reusable template (Builder, Reviewer, Docs, …), defined once and used in every project. It holds:
  - instructions and skills pinned to a commit of `mochkai/agents` / `mochkai/skills`;
  - a default model;
  - a tool-permission policy;
  - the steps the role can perform (code, review, docs).

  If you edit a role, the agents hired from it **pick up the change at their next task**. An agent can override the role's model.
- **Agent:** a worker **hired into one project** from a role. It never moves to another project. To get the same role elsewhere, you hire another agent from it there. An agent has:
  - a name and an avatar;
  - its role;
  - a **model** (provider plus model id) that you can change at any time;
  - an **autonomy** level, a daily budget and a status.
- **Workspace:** each agent has its own **persistent volume** in its project. It holds the repo clone, installed dependencies, build caches and the agent's **notes** about the project. Steps start warm, and the agent builds up knowledge of that one codebase. Because an agent never leaves its project, nothing carries over between repos. **Reset workspace**, on the agent page, wipes the volume and re-seeds it.
- **Sandbox (warm while busy, asleep when idle):** each agent has one hardened **agent container** mounted on its workspace volume.
  - It **stays running** while the agent has work queued, and for an **idle grace period** after its last task (default 10 min, set per agent or globally), so the next task starts immediately.
  - After the grace period it is **stopped and removed**, so idle agents use no RAM. The next task recreates it, which should take a few seconds (Spike 0 measures this).
  - **Between tasks** the worker resets it: it kills every process except the agent runner, wipes HOME and `/tmp`, and checks that nothing outside the repo and cache paths changed.
  - Credentials are passed **per step, through exec**, never as container env, so an idle container holds no token.
  - **Test and setup steps** still run in their own short-lived containers on the same volume, with their own network profile (none for tests).
- **Continuity** is what makes an agent feel persistent:
  - Each task is **one thread** on the agent's page.
  - Steps within a task resume the same SDK session while the provider stays the same.
  - Answering a question continues that session.
  - After each task the worker writes a **deterministic summary**: title, outcome, PR link, files touched, and review notes. The last 3–5 summaries go into the next brief, alongside the agent's notes file. This can be turned off per agent.
- **Project:** a connected GitHub repo with its own team, board and queues. It records:
  - the default branch;
  - the setup and test commands, auto-detected from `package.json` / `pyproject.toml` and editable;
  - an optional reviewer agent.

  When you add a project, the app offers to hire a starter team from your roles. One click hires, for example, a Builder and a Reviewer.
- **Task:** a card on the board. It is tied to a GitHub issue, which is created if missing. It has an assignee, a priority and a `queue_position`.

**Data model:**
- `roles` (global), `projects`, `agents` (each belongs to one project and one role, and stores its overrides), `agent_workspaces` (volume id, seeded-at sha, last reset), `tasks`
- `task_steps` (step kind, attempt, fix round, status)
- `runs` (one step executed in one sandbox: provider, model, auth mode, image digest, skills commit, session id, base sha, usage, transcript, result)
- `review_verdicts`
- `branch_ownership` (task, issue, branch, base commit, last pushed sha, PR#)
- `provider_accounts`, `usage_windows`
- `inbox_items` (linked to a task, step and run)
- `commands` (an audit log of approvals, cancels, switches and pauses)
- `events`

## Agent slots and queues
- **An agent's slot is taken only while one of its steps is running.** Tasks waiting in `needs_you`, for a reviewer or for CI release it. While Auto is off, a parked task keeps its place but doesn't block the agent's next assigned task.
- **A review is a step job on the reviewer's own queue.** The reviewer must be another agent in the same project, never the assignee, which the UI enforces. This prevents deadlocks.
- **Task boundaries:** a task can be assigned only to an agent in its own project.
- **Order lives in Postgres, not pg-boss.** Order is `tasks.queue_position`, so the queue can be reordered by dragging. pg-boss carries only step jobs and per-agent wake-ups, using a singleton key per agent.
- **Claims are atomic:** `UPDATE … WHERE assignee IS NULL … FOR UPDATE SKIP LOCKED`. Two Auto agents can't take the same task.
- **The launcher enforces a global sandbox semaphore** (default 1).

## Task lifecycle
```
backlog → queued → in_progress ─→ in_review (PR open) ─→ done (merged)
                       ↕                  ↓ changes requested → in_progress
                   needs_you              ↓ PR closed / branch deleted → needs_you
             (question, approval,
              limit, conflict,      any → cancelled (keep or close branch/PR: your choice)
              fix loop exhausted)
```
Steps inside `in_progress`:
1. **Intake.** Fetch the issue, or have the agent draft it and the worker create it.
2. **Branch.** The worker creates `<type>/<issue#>-<slug>`.
3. **Plan**, with an optional approval in the Inbox.
4. **Code.**
5. **Test.** This step is deterministic and uses no LLM.
6. **Open a draft PR.**
7. **Agent check.** This runs only if the project has a reviewer agent.
8. **Fix loop**, at most 2 rounds. If the rounds run out, the task goes to `needs_you`.
9. **Mark the PR ready for review.**

You always do the human review **on the PR in GitHub**. When you request changes there, the task goes back to `in_progress`. The worker never merges.

**Restart safety:**
- Every side effect (issue, branch, push, PR) has an idempotency key. The worker records its external ids before and after the call, and on a retry it reconciles against GitHub instead of repeating the call.
- The pg-boss `expireIn` is longer than the sandbox timeout, so a step is never run twice at once.
- The launcher labels its containers and removes orphans when it starts.

**Cancel and Pause:**
- **Cancel** writes a command. The launcher kills the container, the auth lease is released, and the run is marked cancelled.
- **Pause agent** and **Pause all** stop new picks. They then let the current step finish or kill it, and you choose which.
- **Precedence:** Pause all > agent paused > usage limit or budget > Auto. The card shows the result as one sentence, for example "Idle · Auto on · next: #42 (Docs)".

## Autonomy (one setting per agent)
- **Manual.** Assigning a task queues it. You press **Start** on each task.
- **Auto.** When idle, the agent starts the next task in its own queue. It also takes unassigned tasks, but only ones labelled `cf:ready` in its own project that match its role. Turning Auto on opens a confirmation sheet that says exactly what will happen: which projects and labels, the daily budget, what still needs approval, and how to stop it. **Auto can be turned on only after the hardening milestone and the first approved PR.**
- **Later:** auto-merge, labelled advanced.

In v1, tool permissions come from the role, and there's no separate Safety control. Unassigned tasks wait in the backlog. A project's default agent is an opt-in setting.

## Models, providers and auth
- **Provider accounts** are set up in Settings. Each provider uses one of two modes, which you can switch at any time:
  - **Subscription:** the owner's own login. For Claude, a `claude setup-token`. For Codex, a ChatGPT `auth.json` from device-code login.
  - **API key.**
- **One owner per install.** Each person self-hosts. Anthropic's terms allow your own subscription in the unmodified CLI/SDK for your own work, but forbid storing or relaying other people's tokens. So there are no shared accounts.
- **Switching takes effect at the next step boundary** and never interrupts a running step.
  - Same provider: the session is resumed.
  - Different provider: the worker writes a carry-over brief from the task state and the last result, and logs it in History.
  - Every Run records the auth mode.
- **AgentAdapter interface.** `ClaudeAdapter` uses `@anthropic-ai/claude-agent-sdk`. `CodexAdapter` uses `@openai/codex-sdk`. `ReplayAdapter` plays back recordings for tests. Each adapter turns:
  - one role definition into that runtime's files (`AGENTS.md`, plus a `CLAUDE.md` that contains `@AGENTS.md`, and skills copied into both skill folders);
  - an abstract permission policy into native flags;
  - one zod schema into native structured output, which the worker checks again;
  - native events into one shared `AgentEvent` stream.
- **Usage limits.** The worker tracks each provider's 5-hour window. Hitting a limit never fails the task. The card turns red ("Claude limit, resets 14:30") and offers **[Switch model]** or **[Wait]**. Automatic fallback is off by default. It never moves from a subscription to a paid API key unless you opt in, and it respects the budget.

## Credentials
- **Sandboxes never get GitHub credentials.**
- **API-key mode:** the egress proxy injects the key, so the sandbox never sees it. Set a spend cap on the key.
- **Claude subscription token:** given to that one step only.
- **Codex `auth.json`:** the worker owns it and lends it under a lease with a TTL, to one sandbox at a time, with the refresh token stripped if Codex accepts an access-only token (checked in Spike 0). If the refresh token has to stay, the worker validates the returned file before writing it back: the schema must match and it must be the same account.
- **Secrets at rest:** provider secrets are encrypted with a key only the worker holds. The web service can write them but can't read them.

## Architecture (docker compose)
```
postgres          agents, projects, tasks, steps, runs, events, inbox, provider accounts, pg-boss
web               Next.js 16 production build: dashboard, API routes, SSE; no Docker access, no secret reads
worker            Node: state machine, step jobs, GitHub sync, clone/bundle, diff validation, push, PR
launcher          only service with the Docker socket (dockerode); fixed hardened spec; global semaphore
egress-proxy      per-step-type allow-lists; injects API keys
sandbox           ephemeral, one per step
pypi/npm mirror   read-only pull-through caches (M6)
```
- **Rollout:**
  - In the walking skeleton, the launcher and proxy run inside the worker process and the worker calls `docker run` directly.
  - The hardening milestone splits them into their own services.
  - A sandbox runs only on your own repos until then.
- **Monorepo** (pnpm workspaces):
  - `apps/web`, `apps/worker`, `apps/cli` (`cf`)
  - `packages/db` (Drizzle schema and migrations)
  - `packages/core` (state machine, zod types)
  - `packages/agents` (adapters)
  - `images/sandbox` (Node and Python toolchains)
- **Realtime:** Postgres `LISTEN/NOTIFY` feeds SSE. Commands are ordinary POSTs.
- **Web security:**
  - The app binds to 127.0.0.1.
  - One owner token comes from a secret file and is stored in an httpOnly cookie, `SameSite=Strict`.
  - Origin and Host allow-lists guard against CSRF and DNS rebinding.
  - The CLI sends the token as a bearer.
- **Tooling:**
  - TypeScript strict, ESLint and Prettier, Vitest, GitHub Actions CI
  - Drizzle: always `generate` + `migrate`, never `push`
  - Testcontainers and Playwright from M2

## GitHub access
- **M1: a fine-grained PAT.** Scope it to the chosen repos with Contents, Issues and Pull requests read/write, and no Workflows. With a PAT, commits and PRs are made under your identity, so GitHub won't let you approve your own PRs. Rulesets that require review won't work yet.
- **M3: a one-click GitHub App** created through GitHub's App Manifest flow. It gives a separate bot identity with short-lived tokens and no `workflow` permission.

## Sandbox
- **Image:** pinned by digest, including the base image, the claude and codex CLIs, Node and Python, and agents/skills at locked commits. Every run records the digest and the skills commit. Renovate comes later.
- **The launcher accepts only** `{role, image digest, workspace id, limits}` and builds a fixed spec. Callers can't pass mounts, caps or networks.
- **Workspace volume:** this is the agent's persistent volume.
  - **Before each task**, the worker makes a bundle of the latest base ref. The sandbox fetches it and checks out a clean task branch **inside the container**, with no network and no credentials.
  - The worker never runs git on the agent's volume, because that volume is untrusted (hooks, config). It works only from the diff the sandbox returns.
  - Caches and `notes.md` persist. Anything else outside the repo is cleared at the start of each task.
- **Hardening:**
  - non-root, cap-drop ALL, no-new-privileges, read-only rootfs
  - HOME on tmpfs, and only the agent's own workspace volume mounted
  - memory, CPU and pids limits plus a timeout
  - telemetry and auto-update turned off
  - DNS kept from becoming an escape route
  - `runsc` (gVisor) is optional while native dockerd is in use, and the default from M6
- **Egress by step type:**
  - **Agent step:** LLM endpoints only.
  - **Setup:** package registries only. Until M6 these are exact public registry hosts, then the mirrors.
  - **Test:** `network=none`, with no LLM credentials.
- **Out:** a result JSON checked against a schema, a diff (not commits), the transcript, usage, and the session file. Git never runs on the sandbox's volume on the worker side.
- **Container lifecycle:**
  - The launcher tracks each agent container as *starting*, *warm (busy)*, *warm (idle, stops at 14:32)* or *stopped*, and the agent card shows this.
  - Warm containers count toward the RAM budget. If a new container needs room, the launcher stops the idle warm container that has been idle longest first.
  - The container is also recreated whenever the image digest, the role or the provider changes, and after Reset workspace.
- **Budget:** about 2 GB per running container. Locally, one runs at a time and at most one or two stay warm.

## Worker safety
- **Cloning:** short-lived tokens through GIT_ASKPASS. No hooks, no LFS smudge, no submodules, and `protocol.file.allow=never`.
- **Checking the diff:**
  - Reject symlinks, gitlinks, mode changes, and edits to `.github/**`, `.gitattributes` and `.gitmodules`.
  - Enforce path and size limits.
  - Scan the diff, commit message and branch name for exact secret values and gitleaks rules.
- **Applying:** the worker applies the diff to its own clean clone, using a 3-way apply against the base sha recorded for that run. A conflict or a diverged remote (for example after a human force-push) sends the task to `needs_you`. It never auto-rebases.
- **Pushing:**
  - The worker pushes only to branches it created and recorded in `branch_ownership`. It never pushes to another task's branch, a human's branch, the default branch or a protected branch.
  - If a branch name already exists and isn't recorded as its own, the task stops and asks.
  - It fast-forwards to pick up commits that humans push, and never force-pushes. A ruleset on `main` is the backstop.
- **Untrusted input:** repo content, issue and PR text, and LLM output are all untrusted. Secrets are redacted from events and PR bodies. An issue named in a task is accepted only if the owner or the App opened it, in an allow-listed repo.

## Dashboard
The left navigation has 6 items:
- **Team** (home): agent cards **grouped by project**, and **Hire agent**, which asks you to pick a project and a role.
- **Board**: one kanban per project, selected with a project switcher, with filters for agent and label.
- **Projects**: each project's settings, its team, and the starter-team offer.
- **Roles**: the global role library, where you create and edit roles and see which agents use each one. Roles is a tab on the Team page, not a seventh nav item.
- **Inbox**: things that need you, with a badge count and a browser notification.
- **Activity**: runs, commits and cost.
- **Settings**: providers and auth mode, GitHub, budgets, and defaults.

**Agent card:**
- Shows the avatar, name and role, a **model chip** (click to switch), the one-sentence status, the current task and its PR link, the queue count, today's cost, and the Auto switch.
- States: Idle (grey), Working (blue, with the last action), Needs you (amber, with actions on the card), Usage limit (red, with Switch model / Wait), Paused (with Resume), and Error (with the reason and Retry).

**Agent page:**
- **Overview + Queue**: the current thread, plus the queue, which you reorder by dragging.
- **History**: past task threads, summaries and model switches.
- **Workspace**: its notes, the cache size, and **Reset workspace**.
- **Settings**: overrides of its role (model, budget, autonomy).

**Onboarding:** a checklist on Team that stays until it's finished:
1. Run the `cf doctor` checks.
2. Connect GitHub (PAT).
3. Connect providers.
4. Add a project and hire its first agent from a role (starter roles are provided).
5. Pick an issue and press Run.
6. Watch it work, then review the PR.
7. Only then does the app offer Auto.

Every page has empty-state copy, and Auto has a "?" explainer.

**`cf doctor`** checks and prints one-line fixes for:
- WSL memory: it reads `.wslconfig`. WSL2 gets only about 50% of host RAM by default, which is about 3.5 GB here.
- Docker Desktop versus native dockerd, and access to the Docker socket.
- Whether `runsc` is installed.
- Repos under `/mnt/*`, which are slow.
- The provider CLIs and logins.
- The GitHub token's scopes.

## Milestones (one PR each, except Spike 0)
- **Spike 0 (no PR, results go in `docs/spikes/`):** check the Anthropic and ChatGPT Go terms. Run a hardened `docker run` by hand with claude and codex, in both subscription and API-key modes, behind a simple proxy. Measure the RAM of the **whole stack**, the time a cold container takes to reach a ready agent, and the RAM an idle warm container uses. Check whether Codex accepts an access-only token and whether its own sandbox conflicts with Docker's.
- **M0 Scaffold:**
  - the monorepo, TS, lint, Vitest and CI
  - compose with Postgres and the Drizzle setup
  - a Next.js shell with token auth, the navigation and the web security headers
  - `cf doctor`
- **M1 Walking skeleton:** one seeded agent and a PAT. **Run on issue #N** starts Claude in a plain hardened `docker run`, with LLM-only egress and your own repos only. The worker validates the diff, pushes, and opens a draft PR. The agent card shows live events, and `ReplayAdapter` tests are included. **This is the first real PR.**
- **M2 Roles, Team & Board:**
  - the global role library with starter roles
  - projects, with setup and test commands auto-detected
  - hiring, editing and retiring agents in a project, and the starter-team offer
  - persistent workspace volumes, with Reset
  - the board, with GitHub issue sync (import and create)
  - per-agent queues with `queue_position` and atomic claims
  - the onboarding checklist
- **M3 Pipeline & Inbox:**
  - plan → code → test → draft PR → agent check → fix loop
  - task steps, idempotency and reconciliation, cancel and pause
  - the reviewer's queue
  - a minimal Inbox (approve, deny, answer)
  - task summaries
  - the GitHub App via the manifest flow
- **M4 Hardening:**
  - the launcher as its own service with the semaphore, and orphan removal
  - warm agent containers with the idle grace period, the reset between tasks, and eviction (M1–M3 use one container per step)
  - the egress proxy with per-step-type profiles, key injection and the DNS rule
  - the credential lease, and encrypted secrets
  - two-phase tests
- **M5 Codex & model switching:**
  - `CodexAdapter` and the auth.json broker
  - subscription and API-key modes for each provider
  - carry-over briefs
  - usage windows, the limit state, and opt-in fallback
- **M6 Autonomy:**
  - Auto, with its confirmation sheet
  - picking `cf:ready` tasks
  - budgets and Pause all precedence
  - package mirrors, with gVisor by default
- **M7 Deploy:** a cloud VM guide (compose, a TLS reverse proxy, secrets, backups).
- **Later:** auto-merge, picking up PR comments, Renovate, a Kubernetes backend, more than one agent on a task, and email notifications.

## Risks
- **Anthropic terms:** subscription use is tolerated only for the owner's own use in the unmodified CLI/SDK. API-key mode is always available.
- **Codex on ChatGPT Go:** OpenAI's help article contradicts itself about whether Go includes Codex. Spike 0 checks this, and an API key is the fallback.
- **Codex SDK on TS:** the TypeScript SDK is at 0.x, and Codex's own sandbox may clash with Docker's. Spike 0 tests this.
- **Workspace poisoning:** a malicious issue or PR could leave something in an agent's volume, such as a poisoned cache or notes, that affects its later tasks **in the same project**. Notes are shown in the UI and can be edited, workspace setup runs without credentials, and Reset workspace wipes the volume.
- **Token theft:** a prompt injection could take a subscription token from inside an agent step. The LLM-only egress limits where it can send it, and API keys never enter the sandbox.
- **RAM:** default WSL2 has about 3.5 GB, so raise it in `.wslconfig`, use a production web build, and run one sandbox at a time.
- **M1 runs with lighter isolation.** It is limited to your own repos, and Auto stays locked until M4.
