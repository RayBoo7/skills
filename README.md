# skills

Agent skill bundles for Cursor and Claude Code: software engineering workflows, personas, skill authoring guides, plus machine learning, LLMs, and data science.

Skills follow the usual layout: a directory per skill with `SKILL.md` containing YAML frontmatter (`name`, `description`) plus markdown instructions.

## Installation

Install **every skill in this repo in one shot** using the Skills CLI `--all` flag (covers all bundles: `ken-swe`, `persona`, `ken-skills`, `ai-ml`):

```sh
npx skills add RayBoo7/skills --all -g -y
```

- `--all` — install all discovered skills (`--skill '*'` plus non-interactive defaults).
- `-g` — global (available in every project); omit for project-only installs.
- `-y` — skip confirmation prompts.

List what would be installed (no writes):

```sh
npx skills add RayBoo7/skills -l -y
```

Install a subset:

```sh
npx skills add RayBoo7/skills --skill pytorch --skill karpathy-guidelines -g -y
```

Browse discovery at [skills.sh](https://skills.sh/).

## Bundles

Each bundle is a top-level folder with `.claude-plugin/plugin.json` and a `skills/` directory.

### [ken-swe](./ken-swe/README.md)

Software engineering lifecycle — feature development, bug fixing, PRDs, code review, frontend design, and polish.

### [persona](./persona/README.md)

Role-based personas — engineering, web design, fullstack, editorial, SEO, Playwright testing.

### [ken-skills](./ken-skills/README.md)

Skill authoring — scaffold, review, and improve `SKILL.md` files against clear guidelines.

### [ai-ml](./ai-ml/README.md)

Machine learning, deep learning, LLM patterns, and data science. See [ai-ml/README.md](./ai-ml/README.md) for the skill name list.

## Local workflow

```sh
./skills.sh list
./skills.sh new <bundle> <skill-name>
./skills.sh link
./skills.sh link ken-swe
./skills.sh unlink [bundle]
```

## Publishing

Keep the GitHub repo **public** so `npx skills` can clone it. After changes, push to `main`; the CLI pulls from `https://github.com/RayBoo7/skills`.
