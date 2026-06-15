<p align="center">
  <h1 align="center">Hermes Skills — Public</h1>
  <p align="center">
    <strong>Reusable, battle-tested skills for <a href="https://github.com/NousResearch/hermes-agent">Hermes Agent</a> by Nous Research.</strong>
  </p>
  <p align="center">
    <a href="#skills">Skills</a> · <a href="#install">Install</a> · <a href="#why">Why</a> · <a href="#contribute">Contribute</a>
  </p>
</p>

---

## Skills

| Skill | What it does | Version |
|-------|-------------|---------|
| **systematic-debugging** | 4-phase root cause debugging. No fixes without investigation first. | v1.2 |
| **test-driven-development** | RED-GREEN-REFACTOR. Enforce tests before code. Delete code that wasn't TDD'd. | v1.1 |
| **requesting-code-review** | Pre-commit verification: security scan, quality gates, independent reviewer subagent, auto-fix loop. | v2.0 |
| **writing-plans** | Implementation plans for complex tasks. Bite-sized chunks, exact file paths, copy-pasteable code. | v1.2 |
| **context-bench** | Auto-injects project context into Claude Code sessions. → [Separate repo](https://github.com/nessos666/context-bench) | v1.0 |

## Install

Copy any skill folder into your Hermes skills directory:

```bash
# Clone this repo
git clone https://github.com/nessos666/hermes-skills-public.git

# Copy a skill to Hermes
cp -r hermes-skills-public/systematic-debugging ~/.hermes/skills/
```

The skill becomes available immediately. Use it via `/skill systematic-debugging` or let the auto-trigger keywords activate it.

## Why These Exist

These skills came from hundreds of hours of real use. They enforce discipline that human developers skip under pressure:

- **systematic-debugging** — The Iron Law: no fixes without root cause investigation. Prevents the "try 5 random fixes" death spiral.
- **test-driven-development** — If you didn't watch the test fail, you don't know if it tests the right thing.
- **requesting-code-review** — No agent should verify its own work. Fresh context finds what you miss.
- **writing-plans** — A good plan makes implementation obvious. If someone has to guess, the plan is incomplete.

They work standalone or chained: plan → TDD → code review → debug if needed.

## Philosophy

1. **Self-improving** — Each bug found adds a new pitfall. Skills get better over time.
2. **No shortcuts** — The letter of the rules IS the spirit. Violating process = violating quality.
3. **Agent-native** — Written for AI agents to follow, not just humans to read.
4. **Zero dependencies** — These are markdown files. No packages, no config, no setup.

## Contribute

Found a pitfall? Improved a workflow? PRs welcome. Keep the same structure:

```
skill-name/
├── SKILL.md          # Main skill document (YAML frontmatter + markdown)
└── references/       # Optional: supporting docs linked from SKILL.md
```

## Related

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — The agent runtime
- [context-bench](https://github.com/nessos666/context-bench) — Auto project context for Claude Code
- [nq-strategy-builder](https://github.com/nessos666/nq-strategy-builder) — Systematic trading research framework

---

<p align="center">
  <small>Built with Hermes Agent. No API keys, no token costs, just markdown.<br>
  <strong>github.com/nessos666</strong></small>
</p>
