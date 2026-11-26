# WatchnLearn

Public Agent Skills extracted from tutorial videos. Each skill is a reusable procedure an AI agent can load on demand.

Skills follow the [Agent Skills](https://agentskills.io/specification) open standard and are written in English. Authoring rules, a `SKILL.md` template, and the pre-publish checklist live in [SKILL_STANDARD.md](./SKILL_STANDARD.md).

[![skills.sh](https://skills.sh/b/Anonymo9s/WatchnLearn)](https://skills.sh/Anonymo9s/WatchnLearn)

Review a skill's `SKILL.md` and any bundled files before you install or enable it. Listings and install counts do not guarantee quality or safety. See the [skills.sh security note](https://www.skills.sh/docs).

## Install

Requires [Node.js 22.20 or later](https://github.com/vercel-labs/skills). From your project:

```bash
# Browse skills in this repo without installing
npx skills add Anonymo9s/WatchnLearn --list

# Install (you will be asked which skills and which agents)
npx skills add Anonymo9s/WatchnLearn

# Install one skill into one agent
npx skills add Anonymo9s/WatchnLearn --skill skill-name -a claude-code

# Install for all agents on this machine, available in every project
npx skills add Anonymo9s/WatchnLearn -g

# Pin a release tag when tags exist
npx skills add Anonymo9s/WatchnLearn@v1.0.0 --skill skill-name
```

The CLI is documented in [vercel-labs/skills](https://github.com/vercel-labs/skills) and at [skills.sh/docs](https://www.skills.sh/docs).

Once installed, compatible agents can load a skill when your request matches its description. In some tools you can also invoke a skill by name (for example `/skill-name` in Claude Code, or `$skill-name` in Codex).

## Skills by category

Categories will grow over time. Skills live at `skills/<category>/<skill-name>/`.

### video/

Editing, hooks, pacing, and other video-making procedures.

_No skills published yet._

### ai-tools/

Workflows for AI tools and models (for example image, video, voice, and local-generation tools).

_No skills published yet._

### marketing/

Branding, social posts, and advertising procedures.

_No skills published yet._

### dev/

Programming, site, and app-building procedures.

_No skills published yet._

## Repository layout

```text
skills/
├── video/
├── ai-tools/
├── marketing/
└── dev/
```

Each skill is a folder with a required `SKILL.md` (YAML frontmatter plus instructions). Optional `scripts/`, `references/`, `assets/`, and `evals/` directories are included only when that skill needs them.

## Contributing

1. Read [SKILL_STANDARD.md](./SKILL_STANDARD.md).
2. Add the skill under the right category as `skills/<category>/<skill-name>/SKILL.md`, with `name` equal to the folder name.
3. Write the skill in English, cite the source video in `metadata.source` and in the body, and run the pre-publish checklist.
4. Add a short entry to the category index above.
5. Open a pull request.

## License

A repository license should be chosen before the first skill is published. MIT and Apache 2.0 are common for public skill collections ([vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) uses MIT; many skills in [anthropics/skills](https://github.com/anthropics/skills) use Apache 2.0). Once chosen, add a `LICENSE` file and set the same identifier in each skill's `license` frontmatter field.
