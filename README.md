# changelint

changelint is a rule engine for guiding coding agents to deliver changes to production.

The agent describes the state of a repository and of the change it is making. changelint answers with the rules that still need action, each with ranked suggestions: a commit that mixes a fix with a feature, tests that were never run or take minutes, unfinished work that breaks the build, a change nothing in CI would catch. The agent acts on them and asks again, until the answer is empty.

This repository holds the agent skill. The skill teaches an agent to set changelint up in a repository and to deliver each change through it.

## Install the skill

With the [skills CLI](https://skills.sh), for any agent that reads `SKILL.md` files:

```
npx skills add autonomous-agents-co/changelint
```

With the changelint CLI itself, into `.claude/skills` and `.agents/skills` of the current directory:

```
bunx changelint skill --install
```

Or print it and paste it into your agent:

```
bunx changelint skill
```

## What you need

- [Bun](https://bun.sh). The CLI runs with `bunx changelint`; nothing is installed.
- An API key, created at https://www.changelint.dev/api-keys. A new account starts with $1 of credits.

## Docs

- Introduction: https://www.changelint.dev/docs
- Quickstart: https://www.changelint.dev/docs/quickstart
- For agents, as markdown: https://www.changelint.dev/llms.txt
