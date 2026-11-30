# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- Design plan v3 (`docs/plan.md`): global reusable roles and per-project hired agents (named, switchable model, persistent per-agent workspace volume, warm agent container with idle timeout, per-agent queues and Auto-pick), built-in board synced with GitHub, TypeScript stack (Next.js dashboard, Node worker with pg-boss state machine, Drizzle), per-provider subscription or API-key auth, milestones re-cut.
- Design plan v2 (`docs/plan.md`): container-first architecture with one hardened sandbox per agent step, a sandbox launcher, an egress allow-list proxy and read-only package mirrors; Claude (Pro) and Codex (ChatGPT Go) runners; Postgres store; switchable on-demand/autonomous mode; every task tied to a GitHub issue, with worker-created `<type>/<issue#>-<slug>` branches and push-only-to-own-branches ownership; milestones re-cut (M1a subscription check first).
