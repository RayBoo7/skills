# skills

Ken's Claude skill bundles: software engineering lifecycle, personas, skill authoring, plus **AI/ML & data-science** skills (Mindrally).

## Installation

With the [Skills CLI](https://skills.sh/):

```sh
npx skills add kenlck/skills
```

Install a single bundle (example):

```sh
npx skills add kenlck/skills@mindrally-ml
```

Use `kenlck/<repo>` to match your public GitHub repository name. If this repo is named `boo` instead of `skills`, run `npx skills add kenlck/boo` (or your actual `owner/repo`).

## Bundles

### [ken-swe](./ken-swe/README.md)

Software engineering lifecycle — feature development, bug fixing, PRD writing, code review, frontend design, and polish.

| Skill | Phase | Description |
|-------|-------|-------------|
| `karpathy-guidelines` | Foundation | Behavioral guardrails: surface assumptions, simplicity first, surgical changes, goal-driven execution |
| `grill-me` | Planning | Relentlessly interview a plan until every decision branch is resolved |
| `grill-with-docs` | Planning | Grill a plan against existing CONTEXT.md / ADRs; sharpen terminology and update docs inline |
| `write-a-prd` | Planning | Write a PRD with embedded design direction |
| `prd-to-plan` | Planning | Break a PRD into phased tracer-bullet vertical slices |
| `feature-dev` | Implementation | Staged feature development: requirements → exploration → architecture → implementation → review |
| `frontend-design` | Implementation | Build distinctive, production-grade frontend interfaces |
| `bug-fix` | Debugging | Structured bug fixing: reproduce → root cause → fix design → implement → regression check |
| `code-review` | Quality | Parallel multi-angle code review: simplicity, bugs, conventions & security |
| `simplify` | Quality | Simplify and refine recently changed code |
| `polish-ui` | Quality | Final quality pass before shipping |

### [persona](./persona/)

Role-based personas — activate a specialist mindset for engineering, design, fullstack work, and testing.

| Skill | Description |
|-------|-------------|
| `software-engineer` | Senior engineer persona: clean architecture, SOLID principles, pragmatic problem-solving |
| `web-design-engineer` | Web design engineer persona: distinctive, production-grade UI with HTML/CSS/JS |
| `fullstack-developer` | Fullstack developer persona: end-to-end thinking across frontend, backend, and data layer |
| `playwright-test-engineer` | Playwright test engineer persona: robust, maintainable E2E test coverage |
| `editorial-engineer` | Senior content engineer persona: plan, research, write, and edit blog posts end-to-end |
| `seo-engineer` | Senior SEO engineer persona: technical SEO, on-page, content strategy, GEO/AEO, and agent-readiness |

### [ken-skills](./ken-skills/README.md)

Skill authoring toolkit — write, review, and improve Claude Code skills.

| Skill | Description |
|-------|-------------|
| `write-a-skill` | Scaffold a new skill through requirements gathering and iterative drafting |
| `review-skill` | Audit a skill against guidelines and produce a structured report |
| `enhance-skill` | Review a skill and apply improvements to structure and content quality |

### [mindrally-ml](./mindrally-ml/README.md)

AI, ML, and data science — curated from [Mindrally](https://github.com/mindrally-ai/skills).

Includes skills such as: `analytics-data-analysis`, `anthropic-claude-development`, `autogen-development`, `computer-vision-opencv`, `data-analysis-jupyter`, `data-analyst`, `data-jupyter-python`, `deep-learning`, `deep-learning-python`, `deep-learning-pytorch`, `jax-best-practices`, `langchain-development`, `llamaindex-development`, `llm`, `machine-learning`, `matplotlib-best-practices`, `meta-prompt`, `nlp-natural-language-processing`, `numpy-best-practices`, `openai-api-development`, `pandas-best-practices`, `pytorch`, `scipy-best-practices`, `scikit-learn-best-practices`, `transformers-huggingface`.

## Local workflow (symlinks)

```sh
./skills.sh list
./skills.sh new <bundle> <skill-name>
./skills.sh link
./skills.sh link ken-swe
./skills.sh unlink [bundle]
```

## Publishing to GitHub

1. Create a **public** repository on GitHub (e.g. `kenlck/skills`).
2. From this folder (`boo`): `git init`, commit, add remote `https://github.com/kenlck/skills.git`, push `main`.

After indexing on [skills.sh](https://skills.sh/), others can install with `npx skills add kenlck/skills`.

## Credits

- `ken-swe` / `persona` / `ken-skills` — see original credits in each bundle README.
- `mindrally-ml` — skill content sourced from [mindrally-ai/skills](https://github.com/mindrally-ai/skills) (review each skill's own license/attribution as needed).
