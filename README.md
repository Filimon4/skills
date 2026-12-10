# Skills

Reusable agent skills for installation with the [Skills CLI](https://github.com/vercel-labs/skills).

## Installation

Run this command from your project and follow the prompts to select skills and agents:

```bash
npx skills add Filimon4/skills
```

To install a specific skill, use its name:

```bash
npx skills add Filimon4/skills --skill git-commit
```

Add `--global` to install for your user account instead of the current project. To list available skills without installing them, run:

```bash
npx skills add Filimon4/skills --list
```

To install all skills for all agents without prompts:

```bash
npx skills add Filimon4/skills --all
```
