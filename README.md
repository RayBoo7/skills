# skills

Agent skill bundles for Cursor and Claude Code: software engineering workflows, personas, skill authoring guides, plus machine learning, LLMs, and data science.

Skills follow the usual layout: a directory per skill with `SKILL.md` containing YAML frontmatter (`name`, `description`) plus markdown instructions.

## Installation

Install from GitHub using the Skills CLI (`npx skills`):

```sh
npx skills add <owner>/<repo>
```

Examples (replace `owner/repo` with your public GitHub path):

```sh
npx skills add owner/skills
npx skills add owner/skills@ai-ml
```

Browse and discover bundles at [skills.sh](https://skills.sh/).

## Bundles

Bundles are sibling directories containing `.claude-plugin/plugin.json` and a `skills/` directory. Bundle id in installs is the `name` in that plugin file.

### [ken-swe](./ken-swe/README.md)

Software engineering lifecycle — feature development, bug fixing, PRDs, code review, frontend design, and polish.

### [persona](./persona/README.md)

Role-based personas — engineering, web design, fullstack, editorial, SEO, Playwright testing.

### [ken-skills](./ken-skills/README.md)

Skill authoring — scaffold, review, and improve `SKILL.md` files against clear guidelines.

### [ai-ml](./ai-ml/README.md)

Machine learning, deep learning, LLM app patterns, and data science tooling (PyTorch, Hugging Face, LangChain, LlamaIndex, scikit-learn, NumPy/Pandas/SciPy/JAX, Jupyter, NLP, API patterns, and related topics).

See [ai-ml/README.md](./ai-ml/README.md) for the skill name list.

## Local workflow

Use `./skills.sh` to list bundles, scaffold a new skill, or symlink skills into `~/.claude/skills/`:

```sh
./skills.sh list
./skills.sh new <bundle> <skill-name>
./skills.sh link
./skills.sh link ken-swe
./skills.sh unlink [bundle]
```

## Publishing this repository

Make the repo public on GitHub, push the default branch, then others can install with `npx skills add <your-owner>/<your-repo>` after it appears on the registry.
