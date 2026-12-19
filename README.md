![Ovia Inc — the Memelord logo, from the upstream repository](logo.svg)

# Ovia Inc — Memelord fork

**Fork note.** This repository is a fork of [glommer/memelord](https://github.com/glommer/memelord), held in the Ovia Inc collection for the agent memory lane. Upstream credit stays with Glauber Costa (glommer) and the Memelord contributors. Licence: MIT, preserved from upstream.

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

## What this is

Memelord is an in-process agentic memory system, written in TypeScript and powered by Turso. Coding agents start every session from scratch, repeat past mistakes and lose corrections between sessions. Memelord gives an agent a per-project memory that persists across sessions: a session hook injects the top memories into context, the agent retrieves relevant memories by vector search at task start, reports insights, corrections and user input as it works, flags memories that turn out wrong, and rates retrieved memories at task end so the store improves through reinforcement.

## Story

The agent memory question sits at the centre of managed agent operations: an agent that forgets is an agent that repeats work and repeats errors. Memelord answers the question with a small, local, inspectable design, one database per project, no hosted service in the loop. The fork entered the collection on Dec 18, 2026 as part of a five-repo set from glommer, ordered as the working reference for the OVIA agent memory lane.

## What we hold it for

We hold Memelord as the reference build for persistent agent memory: session injection, retrieval, correction handling and end-of-task rating are the exact behaviours a managed memory layer has to get right. The fork anchors evaluation of memory behaviour in our own agent work before any memory design is settled for client systems.

## Version française — section Ovia

**Note de fork.** Ce dépôt est un fork de [glommer/memelord](https://github.com/glommer/memelord), conservé dans la collection Ovia Inc pour le volet mémoire des agents. Le crédit en amont revient à Glauber Costa (glommer) et aux contributeurs de Memelord. Licence : MIT, préservée depuis le dépôt en amont.

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

**Ce que c'est.** Memelord est un système de mémoire agentique intégré au processus, écrit en TypeScript et propulsé par Turso. Il donne à un agent de codage une mémoire par projet qui persiste entre les sessions : injection des souvenirs principaux au démarrage, recherche vectorielle au début de chaque tâche, signalement des découvertes et des corrections pendant le travail, et notation des souvenirs récupérés en fin de tâche, pour que la mémoire s'améliore par renforcement.

**Ce pour quoi nous le conservons.** Nous conservons Memelord comme référence pour la mémoire persistante des agents : injection de session, récupération, gestion des corrections et notation de fin de tâche sont les comportements exacts qu'une couche de mémoire gérée doit réussir. Le fork sert de base dévaluation pour nos propres travaux sur les agents.

## Versión en español — sección Ovia

**Nota de fork.** Este repositorio es un fork de [glommer/memelord](https://github.com/glommer/memelord), conservado en la colección de Ovia Inc para el área de memoria de agentes. El crédito original corresponde a Glauber Costa (glommer) y a los colaboradores de Memelord. Licencia: MIT, preservada desde el repositorio original.

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, protegen y duran, todo gestionado de principio a fin.

**Qué es.** Memelord es un sistema de memoria agéntica integrado en el proceso, escrito en TypeScript y respaldado por Turso. Ofrece a un agente de codificación una memoria por proyecto que persiste entre sesiones: inyección de los recuerdos principales al inicio, búsqueda vectorial al comenzar cada tarea, registro de hallazgos y correcciones durante el trabajo, y calificación de los recuerdos recuperados al final de la tarea, para que la memoria mejore por refuerzo.

**Para qué lo conservamos.** Conservamos Memelord como referencia para la memoria persistente de agentes: la inyección de sesión, la recuperación, el manejo de correcciones y la calificación al final de la tarea son los comportamientos exactos que una capa de memoria gestionada debe acertar. El fork sirve como base de evaluación para nuestro propio trabajo con agentes.

---

The upstream README follows, unchanged.
<p align="center">
  <img src="logo.svg" width="200" alt="memelord logo">
</p>

# memelord

Persistent memory for coding agents. Powered by [Turso](https://turso.tech).

## The problem

Coding agents start every session from scratch. They repeat the same mistakes, re-discover the same project patterns, and forget corrections the user gave them yesterday.

## How it works

memelord gives agents a per-project memory that persists across sessions and improves over time through reinforcement learning.

### Memory lifecycle

```
Session starts
  |
  +-- SessionStart hook injects top memories into context
  |
  +-- Agent calls memory_start_task("fix the auth bug")
  |     \-- Vector search retrieves relevant memories
  |         "Auth middleware is in src/middleware/auth.rs, not src/auth/"
  |         "Always run 'make check' before committing"
  |
  +-- Agent works on the task...
  |
  +-- Agent discovers something --> memory_report(type: "insight")
  |     "The ORM uses a VDBE architecture: translate -> bytecode -> execute"
  |
  +-- Agent self-corrects --> memory_report(type: "correction")
  |     "Tried src/config.json but config is actually in .env.local"
  |
  +-- User corrects the agent --> memory_report(type: "user_input")
  |     "We use pnpm, not npm"
  |
  +-- Agent finds a retrieved memory was wrong --> memory_contradict(id)
  |     Deletes the bad memory, optionally stores the correction
  |
  +-- Agent finishes --> memory_end_task(ratings)
  |     Rates each retrieved memory 0-3 (ignored -> directly applied)
  |
  \-- SessionEnd hook embeds new memories and runs weight decay
```

### When memories are stored

| Trigger | Category | How |
|---|---|---|
| Agent self-corrects mid-task | `correction` | Agent calls `memory_report` or auto-detected from transcript |
| User corrects the agent | `user` | Agent calls `memory_report` |
| Agent discovers codebase knowledge | `insight` | Agent calls `memory_report` |
| Expensive exploration (50k+ tokens) | `discovery` | Auto-detected by Stop hook |
| Repeated tool failures (3+ in a session) | `correction` | Auto-detected by Stop hook |

### When memories are retrieved

| Trigger | Method |
|---|---|
| Session starts | Top memories by weight injected via SessionStart hook |
| Task starts | Vector similarity search via `memory_start_task` MCP tool |

### How memories improve

Each memory carries a weight that changes based on feedback:

- Agent rates a memory as useful (score 2-3) -> weight increases
- Agent rates a memory as irrelevant (score 0) -> weight decreases
- Memory goes unused across sessions -> gradual time decay
- Agent flags a memory as wrong -> immediately deleted

Weights update via exponential moving average. Memories that consistently help survive; memories that don't eventually get garbage collected.

## Quick start

### Claude Code plugin

```bash
npm install -g memelord
cd your-project
memelord init
```

Restart Claude Code. That's it.

`memelord init` sets up:
- An MCP server (`.mcp.json`) so the agent can call memory tools
- Hooks in `~/.claude/settings.json` so the agent lifecycle is automatically instrumented
- A `.memelord/` directory for the local database

The hooks handle the heavy lifting. At session start, relevant memories are injected into context. At session end, new memories are embedded and weights are decayed. During the session, tool failures are tracked. The agent just needs to call `memory_start_task` when it begins working and `memory_end_task` when it's done.

### Other agents

`memelord init` also configures:
- `.codex/config.toml` for [Codex](https://github.com/openai/codex)
- `opencode.json` for [OpenCode](https://github.com/opencode-ai/opencode)
- `config/mcporter.json` for [OpenClaw](https://github.com/openclaw/openclaw) (via [mcporter](https://mcporter.dev))

These get the MCP server but not hooks (hooks are Claude Code-specific). The MCP tools still work -- the agent just doesn't get automatic lifecycle instrumentation.

#### OpenClaw setup

OpenClaw connects to MCP servers via mcporter. Make sure mcporter is installed:

```bash
npm install -g mcporter
```

After `memelord init`, verify the tools are available:

```bash
mcporter list memelord
```

You should see all 5 memory tools. OpenClaw's mcporter skill will automatically discover and use them during agent sessions.

## MCP tools

| Tool | Description |
|---|---|
| `memory_start_task` | Retrieve relevant memories for a task via vector search. Call at the start of every task. |
| `memory_report` | Store a correction, user input, or insight. |
| `memory_end_task` | Rate retrieved memories and record task outcome. Call when done. |
| `memory_contradict` | Flag a retrieved memory as wrong and delete it. Optionally store the correction. |
| `memory_status` | Show memory system stats. |

## Hooks

| Event | What it does |
|---|---|
| `SessionStart` | Injects top memories into context, stores session metadata |
| `PostToolUse` | Records tool failures for pattern detection |
| `Stop` | Analyzes transcript for self-corrections and expensive explorations |
| `SessionEnd` | Embeds pending memories, runs weight decay, cleans up session files |

## CLI

```
memelord init [dir]           Set up memelord for a project
memelord serve                Start the MCP server
memelord status               Overview: counts, categories, top memories
memelord memories [category]  List all memories
memelord tasks [n]            Show last N tasks with retrievals
memelord log [n]              Compact timeline of tasks and memory events
memelord search <query>       Semantic search across memories
memelord purge [threshold]    Delete memories below weight
```

## SDK

The SDK has no model dependency -- bring your own embedding function.

```ts
import { createMemoryStore } from "memelord";

const store = createMemoryStore({
  dbPath: ".memelord/memory.db",
  sessionId: "session-1",
  embed: yourEmbedFunction, // (text: string) => Promise<Float32Array>
});

await store.init();

// Retrieve relevant memories
const { taskId, memories } = await store.startTask("Fix the auth bug");

// Store a correction
await store.reportCorrection({
  lesson: "Auth middleware is in src/middleware/auth.rs",
  whatFailed: "Looked in src/auth/",
  whatWorked: "Found it in src/middleware/auth.rs",
});

// End task with ratings
await store.endTask(taskId, {
  tokensUsed: 12000,
  toolCalls: 35,
  errors: 2,
  userCorrections: 1,
  completed: true,
  selfReport: memories.map(m => ({ memoryId: m.id, score: 3 })),
});
```

## Architecture

- **Per-project databases**: Each project gets its own `.memelord/memory.db`. No shared state.
- **Local embeddings**: Uses `Xenova/all-MiniLM-L6-v2` (384-dim, quantized, runs on CPU). No API keys needed.
- **Vector search**: Cosine similarity over Turso's `vector32` type. Full scan (no index needed for small datasets).
- **Bun workspaces**: `memelord` (SDK) and `memelord-cli` (CLI + MCP server) are separate packages.

## License

MIT
