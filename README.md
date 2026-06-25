# cursor-skills

A collection of [Agent Skills](https://docs.cursor.com/) I've built and want to share. Each skill is a self-contained folder with a `SKILL.md` file — plain-text instructions plus a little metadata that teaches an AI agent how to perform a specific workflow.

## Skills

| Skill | What it does |
|-------|--------------|
| [`pr-review-coach`](./pr-review-coach) | A Socratic, stateful coach that helps you get better at reviewing pull requests over time — grounded in the real PR and your team's actual conventions. |

## Installing a skill

A skill is just a directory containing a `SKILL.md`. To install one, copy its folder into a skills directory:

```bash
# Personal — available across all your projects
cp -r pr-review-coach ~/.cursor/skills/

# OR Project — committed to and shared within a single repo
cp -r pr-review-coach /path/to/your/project/.cursor/skills/
```

In Cursor, invoke a skill by name (e.g. `pr-review-coach`). Skills with `disable-model-invocation: true` only load when you name them explicitly.

## Using these outside Cursor

The **content** of every skill is model- and tool-agnostic — it's just markdown instructions. The *automatic* discovery and loading is what's specific to the agent runtime.

- **Cursor** — native support; auto-discovery and explicit invocation both work.
- **Claude Code / Claude Agent Skills** — same `SKILL.md` convention (lives in `.claude/skills/`). Largely drop-in; a few frontmatter fields differ but the core works.
- **Other agent frameworks** (LangChain, OpenAI Assistants, custom agents) — no native skill concept, but you can load a `SKILL.md` body as a system prompt or tool instruction yourself.
- **Plain chatbots** (ChatGPT, Gemini, etc.) — paste the `SKILL.md` body into the chat as instructions. It works as guidance; you just lose automatic triggering.

## License

[MIT](./LICENSE) — use, adapt, and share freely.
