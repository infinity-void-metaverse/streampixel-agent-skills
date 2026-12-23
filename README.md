# Streampixel agent skills

Instructions that teach an AI coding agent the build-and-stream loop for Unreal Engine projects: push to GitHub,
[Buildpixel](https://buildpixel.io) compiles and packages in the cloud, [Streampixel](https://streampixel.io) streams
the result, the agent reads the problems (file and line) and pushes again.

| File | For |
|---|---|
| `skills/streampixel/SKILL.md` | Claude Code (an Agent Skill, loaded only when a task is about Streampixel or Buildpixel). Copy the `streampixel` folder to `.claude/skills/` in your project, or to `~/.claude/skills/` for every project. |
| `AGENTS.md` | Codex, Cursor, GitHub Copilot, Gemini CLI and every agent that reads `AGENTS.md`. Copy it to the project root, or append it to yours. |

The easiest way to get both into an Unreal project is the command line itself:

```
npm install -g @streampixel/cli
streampixel init --project <Streampixel project id>
```

It writes the Streampixel section of `AGENTS.md`, the skill, and `streampixel.json`, and keeps your own text. The
files here are the same ones the package ships; they are published separately so they can be read, linked and
installed with skill managers without installing the command line first.

MIT licensed. The command line is documented at https://docs.streampixel.io.
