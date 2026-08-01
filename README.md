# Adam Coggins

I build developer tooling and self-hosted software, mostly TypeScript, and run it all on my own
hardware rather than someone else's. Everything pinned below is deployed and in daily use, not a
demo.

### [forge-lab](https://github.com/cogghaus/forge-lab)

Open-core multi-agent orchestration for AI-assisted development. A hub server owns task state,
local daemons claim work and drive agents, and a dashboard follows it across devices.

The interesting problems were the distributed-systems ones rather than the LLM ones: task leases
with heartbeats so a daemon that dies mid-task self-heals at lease expiry, an append-only migration
chain, and a policy engine that gates what agents are allowed to do. **915 tests.** Fastify, Drizzle,
SQLite, Next.js, pnpm monorepo.

### [notez](https://github.com/cogghaus/notez)

Self-hosted note-taking with real-time collaborative editing, built on Yjs CRDTs with live cursors,
plus a Kanban task board, full-text search, and granular sharing. Ships an MCP server so Claude Code
can read and manage notes directly. Fastify, React 19, TipTap, Prisma, PostgreSQL.

### Also here

[proton-mcp-server](https://github.com/cogghaus/proton-mcp-server) puts Proton Mail behind the Model
Context Protocol: browse, search, read, send, reply, move, delete.

### The homelab it all runs on

Six machines, around 190 containers. Traefik in front, GitHub Actions self-hosted runners on the
target boxes, images to GHCR, deploys by digest so a stale container cannot pass for a fresh one.
Pocket ID for SSO, Infisical for secrets, OpenObserve for logs, metrics and traces, restic to
off-site. Secret scanning is a hard block on every push, enforced by a hook rather than by
remembering to.
