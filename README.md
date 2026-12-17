# skills

My personal [Agent Skills](https://agentskills.io) collection, in the layout the [`skills` CLI](https://github.com/vercel-labs/skills) discovers. Each skill is a directory under `skills/` containing a `SKILL.md` with YAML frontmatter (`name`, `description`).

Repo: <https://github.com/YeEeck/skills> — public, so `npx skills add` works with no authentication.

## Install a skill from this repo

```bash
# from GitHub: install the fast-it skill into your user directory
npx skills add YeEeck/skills --skill fast-it -g

# see what's available without installing anything
npx skills add YeEeck/skills --list

# from a local clone (run from the repo root)
npx skills add . --skill fast-it -g
```

Drop `-g` to install into the current project (`./.claude/skills/`, `./.agents/skills/`, …) instead of your user directory. `-a <agent>` picks a specific target agent, and `-y` skips the prompts.

## Update / remove

```bash
npx skills update fast-it   # re-pull the latest commit of an installed skill
npx skills remove fast-it   # uninstall
```

## Skills

| Skill | What it does |
| --- | --- |
| [`fast-it`](skills/fast-it/SKILL.md) | 先澄清目标与反馈标准，并由用户决定是否为新原型创建 Git 分支，再快速构建完整的 happy path 原型，让人尽快看到效果并基于实际使用继续迭代。原型集成并认可后，如确有延后设计，才在仓库留下极简 TODO。 |
