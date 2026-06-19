# Simplicio Tasks

The **Universal Looping AI Orchestrator** — point it at a body of work and it clears the
queue: open issues, board cards, CI failures, an epic, a milestone. It works on **any**
strong LLM/runtime (Claude, Codex, Copilot, Gemini, Grok, local models, CI agents) with
**no mandatory external dependency**. Every step is something the agent can do directly
with standard tools (shell, git, `gh`, file edit, web). Where the host runtime exposes a
faster native capability, the skill binds it to a named extension point — transparently,
at near-zero token cost — but never requires it.

## How it works

1. **Discover** work-items from whatever source applies (issues, PRs, cards, CI, a list)
   and normalize them to a canonical schema.
2. **Dedup** and scope, then **auto-scale** the plan to the machine's capacity.
3. **Route** each item: a **fast path** for trivial fixes, **continuous heavy-path waves**
   for large or risky queues, with workers reporting back on a fixed schema.
4. **Close** with evidence — draft PRs, status comments, and a self-audit convergence pass
   gated by safety, secret, and human-override checks.

## Installation

```
/add-plugin simplicio-tasks
```

## Quick start

> /simplicio-tasks finish all the open issues

Other invocations the skill recognizes (English and Portuguese both work):

> /simplicio-tasks close the bugs in milestone X
>
> /simplicio-tasks implemente o épico #235
>
> /simplicio-tasks resolva a fila do CI

If you give no argument it defaults to *all open work-items in the default source* and
confirms the scope in one line only if it's ambiguous.

## Skills

**simplicio-tasks** runs the full orchestration loop. Provide a target as the argument;
the skill discovers, dedups, routes, executes, and closes the work, then runs a self-audit
to converge on a clean, evidence-backed result.

## License

MIT — see [LICENSE](LICENSE). Authored by Wesley Simplicio.
Upstream: https://github.com/wesleysimplicio/simplicio-tasks
