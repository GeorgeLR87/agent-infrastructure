# Self-Hosted AI Agent Infrastructure

Architecture notes for a personal AI agent platform I designed and operate on my own server. It runs as an operational assistant across my projects — reading repositories, drafting pull requests on development branches, running scheduled maintenance, and reporting through a messaging channel.

**The deployment is private.** This repo documents how it's built and, more importantly, where the boundaries are — because the interesting engineering problem in agent infrastructure isn't capability, it's containment.

---

## The governing rule

**The agent executes. The human authorizes anything irreversible.**

Every design decision below is downstream of that. An agent with server access, repository write permissions, and an outbound messaging channel is a system that can do real damage quickly and quietly. Capability is easy to add; the hard part is deciding what it must never do alone.

Permissions are split into three explicit tiers:

**Allowed unautonomously** — read the workspace, inspect authorized repositories and documentation, open pull requests on development branches, run enabled skills, restart the gateway.

**Requires human authorization** — merging anything, creating new tracking records, sending messages to third parties, generating heavy artifacts, installing new skills, modifying its own configuration, touching real client data.

**Prohibited outright** — pushing or merging to `main` without explicit authorization, exposing credentials, running destructive operations without double confirmation, printing sensitive data.

---

## Topology

The platform runs under Docker Compose. Traefik v2.11 sits in front as reverse proxy and terminates public HTTP/HTTPS; the agent gateway runs as an internal service behind it, never directly exposed.

The gateway runs in local mode with token authentication and a restricted allowed origin, and trusted proxies are limited to loopback. The control UI is not reachable without authentication.

Browser automation runs headless Chromium over CDP, on a persistent profile inside the data volume rather than an ephemeral install — a distinction that turned out to matter (see incidents).

---

## Memory

Two complementary layers, because they solve different problems.

**Semantic memory** — vector index over documents using `text-embedding-3-small`, for retrieval by meaning rather than filename.

**Layered operational memory** — a working set that keeps context useful without growing unbounded:

| Layer | Window | Load behavior |
|-------|--------|---------------|
| Executive summary | current | always loaded, capped at ~300 lines |
| Hot | last 7 days | always loaded |
| Warm | 8–30 days | loaded when relevant |
| Cold | 30+ days | explicit search only |

Each entity is read as a summary first, with structured detail pulled only when the summary is insufficient. Rotation is driven by last-access time and age.

**Secrets, credentials, tokens, certificates and private directories are excluded from indexing.** A semantic index over everything is a semantic index over your credentials.

---

## Models and execution

Primary model with automatic cross-provider fallback — currently an OpenAI model as primary and an Anthropic model as fallback, so a single provider outage doesn't take the platform down.

Context is pruned on a cache-TTL policy with a one-hour window, and compacted in safeguard mode. A lightweight heartbeat runs hourly and is skipped entirely when the system is already busy — a health check that degrades the system it's checking is worse than no health check.

Concurrency is bounded at every level: the agent runs at most 4 concurrent operations, subagents at most 8, scheduled jobs at most 2. Individual jobs may declare their own model; otherwise they inherit the defaults.

---

## Scheduled automation

| Job | Schedule | Delivery |
|-----|----------|----------|
| Backup | daily, host cron | silent |
| Heartbeat | hourly | silent when healthy |
| Delivery worker + stale watchdog | every 10 min | on demand |
| Session cleanup | weekly | silent |
| Optimization research | weekly | silent |
| Optimization report | weekly | delivered to channel |

The delivery worker holds a lock and flags jobs stuck in a running state without progress as stale, rather than letting them hang indefinitely. Everything else is silent by default: an assistant that reports success every hour trains you to ignore it, so only the weekly report and genuine failures reach me.

---

## Security posture

**Secrets.** Migrated from plaintext configuration values to environment references. Final audit: zero plaintext, zero unresolved.

**Channels.** A dedicated messaging number for the agent, separate from my personal account — mixing them would have merged the agent's identity with my own contacts and permissions. Direct messages are allowlisted, groups are disabled outright, and unknown senders get no access at all.

**Diagnostics.** Commands that dump raw authentication or model status are not used, and their output is never echoed — only redacted checks. This rule exists because of an incident, not in anticipation of one.

---

## Incidents and what they changed

Real failures, and what each one produced beyond a fix:

**Embedding indexing failed on insufficient quota.** Resolved by funding the platform account and re-running the index. The lesson was that a memory system silently degrades when its embedding provider fails — it doesn't error loudly, it just stops remembering.

**A legacy memory index conflicted with the canonical database and caused a restart loop.** The automated repair couldn't resolve it. Rather than deleting either database, I preserved the canonical one and set the legacy index aside under retention. The rule that came out of it: never delete a database to resolve a migration conflict — stop the service, back up, and preserve the canonical state.

**An upgrade runbook assumed a global npm install** when the actual deployment was containerized. Correcting the runbook to pull and recreate the service is the fix; the underlying lesson is that a procedure written from assumption rather than from the running system is a procedure that fails at the worst moment.

**Browser automation couldn't find a supported browser** because it was installed ephemerally inside the container. Resolved by moving to the official browser image with a persistent install in the data volume.

**A model diagnostic printed a partially masked credential.** No exposure occurred, but partial masking is not protection. This produced the standing rule above: never use or repeat raw output from authentication or model status commands.

---

## Stack

- Docker Compose · Traefik v2.11 · SQLite
- Headless Chromium over CDP
- OpenAI and Anthropic model APIs
- `text-embedding-3-small` for semantic retrieval
- Host and application-level cron

---

*Jorge Rangel — [LinkedIn](https://www.linkedin.com/in/jorge-rangel87/)*
