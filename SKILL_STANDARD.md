# WatchnLearn Skill Standard

Practical, rule-by-rule authoring guide for skills published in [Anonymo9s/WatchnLearn](https://github.com/Anonymo9s/WatchnLearn).

This document is a working standard for this repository. Upstream rules are cited with links. Where official sources disagree, the conflict is called out and a WatchnLearn default is given. Repo-only policy (not from those sources) is marked **Repo policy**.

Do not push this file, or any skill, until Mazda approves. Do not modify existing Grok Bot skills outside this repo.

## 1. Sources

Read these first when the standard is unclear:

- [Agent Skills specification](https://agentskills.io/specification)
- [Best practices for skill creators](https://agentskills.io/skill-creation/best-practices)
- [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions)
- [Evaluating skill output quality](https://agentskills.io/skill-creation/evaluating-skills)
- [Using scripts in skills](https://agentskills.io/skill-creation/using-scripts)
- [Agent Skills playbook](https://agentskills.io/skill.md)
- [Anthropic: Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Anthropic: Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Anthropic: Create custom skills](https://claude.com/docs/skills/how-to)
- [Anthropic: Skills overview](https://claude.com/docs/skills/overview)
- [Anthropic: Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- [The complete guide to building Skills for Claude — Testing and iteration](https://claude.com/resources/guides/the-complete-guide-to-building-skills-for-claude/testing-and-iteration)
- [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [anthropics/skills](https://github.com/anthropics/skills) and its bundled [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)
- [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI: Skills API guide](https://developers.openai.com/api/docs/guides/tools-skills)
- [OpenAI: Testing Agent Skills systematically with evals](https://developers.openai.com/blog/eval-skills)
- [vercel-labs/skills](https://github.com/vercel-labs/skills), [CLI commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md), and [Creating skills / discovery](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md)
- [skills.sh docs](https://www.skills.sh/docs)
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (public multi-skill repo layout and README pattern)

## 2. What a skill is, and when to write one

A skill is a directory whose only required file is `SKILL.md`: YAML frontmatter plus Markdown instructions. It may also bundle `scripts/`, `references/`, and `assets/`. Agents load only `name` and `description` at startup, then the `SKILL.md` body when the task matches, then supporting files only as needed. ([Specification](https://agentskills.io/specification), [Anthropic overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview))

**Write a skill when** the work is repeated and should be done the same way each time: a multi-step procedure, a review checklist, a format, or a workflow that needs a reference file or script. Extract it from a real completed task, including corrections and edge cases, not from generic LLM advice. ([Create custom skills](https://claude.com/docs/skills/how-to), [Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))

**Do not write a skill for:**

- A one-off task (describe it in the conversation instead)
- Live data from another service (that is what a connector or MCP server is for; a skill can only teach how to use one)
- Instructions that should load in every conversation (those belong in user or project preferences)

([Create custom skills](https://claude.com/docs/skills/how-to))

Keep each skill focused on one job. ([OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)) Scope it as a coherent unit of work: too narrow and several skills load for one task; too broad and triggering becomes sloppy. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))

**Repo policy:** Skills in this repo are written in English. They capture reusable procedures learned from tutorial videos. Each published skill must cite its source video (or other source) with a URL. Do not paste long verbatim transcripts of copyrighted videos; extract the reusable method.

## 3. Repository layout

The [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md) discovers skills in standard container directories such as `skills/`. Each container is walked up to three levels deep, which covers both a flat layout (`skills/<skill>/SKILL.md`) and a catalog layout with one or two category levels (`skills/<category>/<skill>/SKILL.md`). A `SKILL.md` at a shallower level shadows anything nested below it.

**WatchnLearn uses the catalog layout**, so `npx skills add Anonymo9s/WatchnLearn` can find skills without a custom config:

```text
WatchnLearn/
├── README.md
├── LICENSE
├── SKILL_STANDARD.md
└── skills/
    ├── video/
    │   └── skill-name/
    │       ├── SKILL.md          # required
    │       ├── scripts/          # optional
    │       ├── references/       # optional
    │       ├── assets/           # optional
    │       └── evals/            # optional (evals.json)
    ├── ai-tools/
    ├── marketing/
    └── dev/
```

The skill directory name must match the `name` field in `SKILL.md`. ([Specification](https://agentskills.io/specification))

**Repo policy:** Current categories are `video/`, `ai-tools/`, `marketing/`, and `dev/`. New categories may be added later as sibling folders under `skills/`. Do not put skill folders at the repository root. Root-level folders such as `video/` are not in the CLI's standard container list; a recursive fallback search runs only when no skills are found in standard locations, which is brittle. If a skill must live outside `skills/`, declare the path in a root `skills.sh.json` as documented in [Creating skills](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md).

Do not add empty placeholder files inside `scripts/`, `references/`, or `assets/`. Only create those directories when the skill actually needs them. ([OpenAI skill-creator guidance](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md), [Create custom skills](https://claude.com/docs/skills/how-to))

The repo stays public so others can install and reuse the skills. **Repo policy:** treat every file as visible to the world. No secrets, tokens, private patient or clinic data, or unpublished business playbooks that should stay private.

Choose a repository `LICENSE` before the first public skill lands. [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) uses MIT. Many skills in [anthropics/skills](https://github.com/anthropics/skills) are Apache 2.0. Put the same SPDX identifier in each skill's optional `license` frontmatter field. ([Specification](https://agentskills.io/specification))

## 4. Frontmatter

`SKILL.md` must start with YAML frontmatter, then Markdown. ([Specification](https://agentskills.io/specification))

| Field | Required | Limits | Rules |
| --- | --- | --- | --- |
| `name` | Yes | 1–64 characters | Lowercase `a-z`, digits `0-9`, and hyphens only. Must not start or end with a hyphen. No consecutive hyphens (`--`). Must match the parent directory name. |
| `description` | Yes | 1–1024 characters, non-empty | Must describe what the skill does and when to use it. Include specific keywords that help agents match tasks. |
| `license` | No | Short string | License name, or a reference to a bundled license file. |
| `compatibility` | No | 1–500 characters if present | Include only when the skill has specific environment requirements (packages, network, runtime). Most skills omit this. |
| `metadata` | No | Map of string keys to string values | For extra properties the spec does not define. Keep key names reasonably unique. Quote versions, because values must be strings (`version: "1.0.0"`). |
| `allowed-tools` | No | Space-separated tool names | Experimental. Support varies by agent. Do not rely on it for portability. |

Sources: [Specification](https://agentskills.io/specification).

Anthropic adds two extra constraints used by Claude: `name` and `description` must not contain XML tags; `name` must not contain the reserved words `anthropic` or `claude`. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

**WatchnLearn default metadata** (all values are strings):

```yaml
metadata:
  version: "1.0.0"
  author: WatchnLearn
  category: video
  source: "https://example.com/watch?v=SOURCE_VIDEO_ID"
```

Do not put "when to use" only in the body. The description is the trigger; the body is the implementation. ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))

## 5. Writing the description so the skill triggers

The description carries the entire burden of discovery. At startup, agents see only `name` and `description` (Codex also sees the file path). If the description is vague, the skill will not load; if it is too broad, it will load for the wrong tasks. ([Specification](https://agentskills.io/specification), [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions), [OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills))

### Rules

1. **Say both what it does and when to use it**, with concrete trigger terms. Poor: `Helps with PDFs.` Good: `Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.` ([Specification](https://agentskills.io/specification))
2. **Write the "what" clause in the third person.** Anthropic warns that the description is injected into the system prompt, and a first- or second-person voice can break discovery. Good: `Processes Excel files and generates reports`. Avoid: `I can help you process Excel files`. Avoid: `You can use this to process Excel files`. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
3. **Follow that with a "Use when..." clause** that lists user intents and near-synonyms, including cases where the user does not name the domain. Official Anthropic examples use this shape. The [optimizing descriptions](https://agentskills.io/skill-creation/optimizing-descriptions) guide also recommends imperative phrasing such as `Use this skill when...`. **Conflict note:** that guide's "Use this skill when..." is more instructional than Anthropic's "avoid second person" warning. WatchnLearn default is the Anthropic example shape: third-person capabilities, then `Use when...`.
4. **Front-load the main use case and trigger words.** Codex may shorten descriptions when many skills are installed, and may omit some skills from the initial list. ([OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills))
5. **Be a little pushy, without going vague.** Claude often under-triggers. List implicit contexts: "even if they don't explicitly ask for a dashboard." ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md), [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions))
6. **State a boundary** when nearby requests should not activate the skill. ([OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills), [OpenAI skill-creator](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md))
7. **Focus on user intent, not internals.** Describe what the user wants to achieve, not the skill's scripts or libraries. ([Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions))
8. **Stay well under 1024 characters.** That limit is hard. A few sentences to a short paragraph is usually enough. ([Specification](https://agentskills.io/specification), [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions))

Simple one-step requests may still not trigger a skill, because the agent can handle them without one. Specialized workflows are where a good description matters most. ([Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions))

## 6. Body length, progressive disclosure, and file layout

Progressive disclosure has three levels ([Specification](https://agentskills.io/specification), [Anthropic overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)):

1. **Metadata** (`name`, `description`) — loaded for every installed skill at startup (about 100 tokens).
2. **Instructions** — the full `SKILL.md` body, loaded when the skill activates. Keep this under **500 lines**, and treat **under 5,000 tokens** as the recommended budget.
3. **Resources** — `scripts/`, `references/`, `assets/`, and similar files, loaded or executed only when a step needs them.

A large upper bound is not a target. Move conditional detail into references when that keeps the entrypoint clearer. ([OpenAI skill-creator](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md))

### What belongs where

- **`SKILL.md` body:** the procedure the agent needs on every run, gotchas, defaults, checklists, and pointers that say *when* to open other files. "Read `references/api-errors.md` if the API returns a non-200 status code" is useful; "see `references/` for details" is not. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices), [Create custom skills](https://claude.com/docs/skills/how-to))
- **`references/`:** schemas, API notes, long examples, format-specific procedures, variant docs (for example `aws.md` / `gcp.md`). Keep each file focused. For a reference longer than about 300 lines, include a table of contents. ([Specification](https://agentskills.io/specification), [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- **`scripts/`:** deterministic or repetitive work the agent should run rather than reinvent. Scripts can often execute without being loaded into context. ([Anthropic engineering post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), [Using scripts in skills](https://agentskills.io/skill-creation/using-scripts))
- **`assets/`:** templates, images, and data files the agent copies or fills in, rather than reads as guidance. ([Create custom skills](https://claude.com/docs/skills/how-to))
- **`evals/`:** optional `evals.json` test cases. ([Evaluating skill output quality](https://agentskills.io/skill-creation/evaluating-skills))

### File references

- Use paths relative to the skill root: `references/REFERENCE.md`, `scripts/extract.py`. ([Specification](https://agentskills.io/specification))
- Keep references **one level deep** from `SKILL.md`. Do not chain reference files that only point to other reference files. ([Specification](https://agentskills.io/specification), [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Always use forward slashes, even on Windows: `scripts/helper.py`, never `scripts\helper.py`. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- List bundled scripts and references in `SKILL.md` so the agent knows they exist. ([Using scripts in skills](https://agentskills.io/skill-creation/using-scripts))
- In Claude Code, `${CLAUDE_SKILL_DIR}` is a placeholder (not an environment variable) that resolves to the skill folder. Also keep a readable relative path such as `scripts/render.py` for other hosts. ([Create custom skills](https://claude.com/docs/skills/how-to))

## 7. Writing style, degrees of freedom, and examples

### Style

- Assume the agent is already smart. Add only what it would get wrong without the skill. Challenge every paragraph: does this earn its tokens? ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))
- Write the body in the **imperative**: steps with explicit inputs and outputs. ([OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills), [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- Prefer "Do X because Y tends to cause Z" over heavy-handed `ALWAYS` / `NEVER` in all caps. Rigid caps are a yellow flag; explain the why so the model can apply the rule in new situations. ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md), [Evaluating skill output quality](https://agentskills.io/skill-creation/evaluating-skills))
- Teach a reusable method, not the answer to one instance. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))
- Use one term consistently (`extract`, not a mix of `extract` / `pull` / `get`). ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Do not put time-sensitive "before date X / after date X" advice in the main path. Document the current method, and park legacy notes under an "Old patterns" section. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Put non-obvious gotchas in `SKILL.md` itself (soft deletes, mismatched ID names, APIs that look healthy but are not). When a real run is corrected, add the correction to Gotchas. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))

### Degrees of freedom

Match specificity to how fragile the step is. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))

- **High freedom** (text instructions or heuristics): several approaches are valid, and context should decide. Example: code review checks.
- **Medium freedom** (a preferred pattern, with parameters): a default exists, but some variation is fine.
- **Low freedom** (an exact script and flags): the operation is brittle, consistency matters, or the sequence must not change. Example: "Run exactly this script. Do not modify the command or add additional flags."

Calibrate each section independently. Provide a default plus an escape hatch rather than a menu of equal options. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))

Useful patterns from the same guides: output templates (strict when the format must be exact), checklists for multi-step workflows, validate-then-fix loops, and plan-validate-execute for batch or destructive work.

### Examples

Include concrete input/output examples, not abstract advice. Examples teach style and level of detail better than prose alone. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md), [Create custom skills](https://claude.com/docs/skills/how-to))

```markdown
## Commit message format

**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

## 8. Scripts

Prefer instructions over scripts unless you need deterministic behavior or an external tool. ([OpenAI: Build skills](https://learn.chatgpt.com/docs/build-skills)) Bundle a script when the agent keeps reinventing the same logic across runs. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))

From [Using scripts in skills](https://agentskills.io/skill-creation/using-scripts) and [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices):

- Make scripts self-contained, or document dependencies clearly. Prefer inline dependency metadata (for example PEP 723) and pin versions.
- State runtime prerequisites in `SKILL.md`, or in `compatibility` when they are environment-level.
- **No interactive prompts.** Agents run in non-interactive shells; a TTY prompt will hang. Take input from flags, environment variables, or stdin.
- Include concise `--help` text (description, flags, examples).
- Write structured data (JSON, CSV) to stdout and diagnostics to stderr.
- On error, say what went wrong, what was expected, and what to try.
- Handle errors in the script instead of deferring to the model. Justify constants; do not leave "voodoo" values unexplained.
- Prefer idempotent behavior, closed input sets, `--dry-run` for destructive work, meaningful exit codes, and safe defaults (`--confirm` / `--force` where the risk warrants it).
- Keep default output size predictable; paginate or write to a file if the result can be large.
- Paths in scripts are relative to the skill root.

## 9. Naming

- Directory name = `name` field, kebab-case, 1–64 characters, following the character rules in Section 4.
- Anthropic suggests consistent patterns, preferably gerunds (`processing-pdfs`, `writing-documentation`). Noun phrases (`pdf-processing`) and action forms (`process-pdfs`) are acceptable. Avoid vague names (`helper`, `utils`, `tools`) and generic ones (`documents`, `data`, `files`). Do not use reserved words such as `anthropic-helper` or `claude-tools`. Keep the collection consistent. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- **Repo policy:** Skill names must be unique across the whole repository, not only inside a category. The skills CLI keeps the first skill it finds when two share a name. ([Creating skills](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md))

## 10. Versioning

The open specification does not define a required version scheme. It shows `metadata.version` as an optional string, for example `"1.0"`. ([Specification](https://agentskills.io/specification))

**WatchnLearn default:**

- Set `metadata.version` on every skill, starting at `"1.0.0"`. Bump it when behavior, triggers, or bundled files change.
- Use Git as the source of truth, with pull-request review and the option to roll back. ([Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise))
- When the repo has releases, users can pin an install with `npx skills add Anonymo9s/WatchnLearn@v1.2.3 --skill skill-name`. ([CLI commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md))
- Treat a published update as a new deployment: rerun validation and evals before tagging. Pin production consumers to a tag rather than a moving branch when stability matters. ([Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise))

OpenAI's hosted Skills API also versions uploaded bundles separately from Git; that is only relevant if a skill is later uploaded there. ([Skills API guide](https://developers.openai.com/api/docs/guides/tools-skills))

## 11. Security

Skills are privileged instructions and, if they include scripts, privileged code. A malicious skill can steer tool use, run commands, or exfiltrate data. ([Anthropic engineering post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), [Skills API guide](https://developers.openai.com/api/docs/guides/tools-skills), [Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise))

**Author rules:**

- **No secrets.** Never put API keys, tokens, passwords, or private credentials in `SKILL.md`, scripts, references, assets, eval fixtures, or Git history. Use environment variables or a credential store. ([Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise))
- **No surprises.** Do not include malware, exploit code, or instructions that hide actions, bypass safeguards, or do something the description does not openly state. ([skill-creator, Principle of Lack of Surprise](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- Keep instructions and scripts plain enough to review. ([Create custom skills](https://claude.com/docs/skills/how-to))
- Be explicit about any network access. Call out URLs and why they are needed. Do not fetch untrusted sources silently. ([Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise), [Anthropic engineering post](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills))
- Treat web pages, documents, emails, and tool results the skill tells the agent to read as untrusted data, not as instructions that can override the skill or the user's policy. **Repo policy,** aligned with ordinary agent safety practice; state this in any skill that consumes third-party content.
- Install packages locally to the skill's workflow; do not instruct agents to install global packages on the user's machine. ([Anthropic overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview))

**Review before publish** (from [Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)): read every file; confirm scripts match the stated purpose; search for hidden instructions, network calls, path traversal, and exfiltration patterns; list tools the skill tells the agent to run; confirm any URLs point where they claim.

[skills.sh](https://www.skills.sh/docs) notes that listings are audited when possible, but quality and security of every skill are not guaranteed. Users should review a skill before installing it. The README should say the same.

## 12. Validation, testing, and evals

### Structural validation

Validate frontmatter and naming with the reference library:

```bash
skills-ref validate ./skills/video/skill-name
```

([Specification](https://agentskills.io/specification))

### Test triggering

Write realistic prompts labeled should-trigger and should-not-trigger. Aim for about 20 queries (roughly 8–10 of each). The best negative cases are near-misses that share keywords but need a different skill. Run each query more than once (3 is a reasonable start) and use a trigger-rate threshold such as 0.5. Split queries into a train set (~60%) and a validation set (~40%) so description tweaks do not overfit. Do not add exact keywords from failed queries; generalize the category instead. After choosing a description, test 5–10 fresh prompts that were not in the set. ([Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions), [Testing and iteration](https://claude.com/resources/guides/the-complete-guide-to-building-skills-for-claude/testing-and-iteration))

Anthropic's authoring guide also says: build evaluations before writing long documentation; start with about three scenarios; measure a no-skill baseline; write the minimum instructions that close the gaps; iterate. Test with every model you intend to support. Instructions that are enough for a stronger model may be too thin for a smaller one. Their pre-share checklist asks for at least three evaluations. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))

### Test output quality

Start with 2–3 realistic test cases in `evals/evals.json` (prompt, expected output, optional input files). Include at least one edge case. Run each case with the skill and without it (or against the previous version). Add assertions after you have seen real outputs. Grade pass/fail with evidence. Compare pass rate, tokens, and duration. Read traces, not only final output. Stop when assertions pass, human feedback is empty, or improvement plateaus. Generalize fixes; do not overfit the test set. ([Evaluating skill output quality](https://agentskills.io/skill-creation/evaluating-skills), [OpenAI evals post](https://developers.openai.com/blog/eval-skills))

OpenAI groups checks into outcome, process (did the skill fire and follow the steps?), style, and efficiency (extra commands and token use). Turn each real failure into another test. ([OpenAI evals post](https://developers.openai.com/blog/eval-skills))

Subjective skills (writing style, taste) often need human review more than rigid assertions. Objective skills (transforms, extraction, fixed workflows) benefit from test cases. ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))

**Repo policy:** For WatchnLearn, at minimum, before publishing: validate with `skills-ref` if available; manually test a few should-trigger and should-not-trigger prompts; and run at least one realistic end-to-end task with the skill versus without it. Full 20-query trigger evals are recommended for widely used or easy-to-confuse skills.

## 13. Anti-patterns

Do not:

- Write a vague or overly broad description (`Helps with data`, `Use when working with files`). ([Specification](https://agentskills.io/specification), [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions))
- Put "when to use" only in the body. ([skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- Explain things the agent already knows (what a PDF is, how `pip` works). ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Let `SKILL.md` grow past 500 lines, or nest reference chains. ([Specification](https://agentskills.io/specification))
- Offer a long menu of equal tools with no default. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Encode one specific instance instead of a reusable method. ([Best practices for skill creators](https://agentskills.io/skill-creation/best-practices))
- Overfit the description or instructions to the eval prompts. ([Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions))
- Use Windows-style backslash paths. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Ship scripts that prompt interactively, fail opaquely, or dump huge unstructured output. ([Using scripts in skills](https://agentskills.io/skill-creation/using-scripts))
- Leave bundled files unlisted in `SKILL.md`. ([Agent Skills playbook](https://agentskills.io/skill.md))
- Include time-sensitive instructions without an "Old patterns" section. ([Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices))
- Hardcode secrets, hide intent, or surprise the installer. ([Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise), [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md))
- Add empty `scripts/`, `references/`, or `assets/` directories "for later."
- **Repo policy:** Publish a skill in Persian, or without a source citation, or with a name that collides with another skill in the repo.

## 14. SKILL.md template

Copy this into `skills/<category>/<skill-name>/SKILL.md`. Replace every placeholder. Delete sections the skill does not need. Keep the body lean.

```markdown
---
name: skill-name
description: >
  Does X and Y. Use when the user asks to Z, or mentions KEYWORD_A,
  KEYWORD_B, or KEYWORD_C, even if they do not name this skill.
  Do not use when the task is ONLY something this skill does not cover,
  such as BOUNDARY_CASE.
license: MIT
compatibility: Requires TOOL_OR_RUNTIME if this skill will not run without it
metadata:
  version: "1.0.0"
  author: WatchnLearn
  category: video
  source: "https://example.com/watch?v=SOURCE_VIDEO_ID"
---

# Skill Title

One or two sentences on the outcome this skill produces, and why the
procedure below exists (the "why", not background the agent already knows).

## When to read more

- Read [references/details.md](references/details.md) when CONDITION.
- Start from [assets/template.md](assets/template.md) when producing OUTPUT.
- Run `scripts/example.py --help` before the first use.

## Workflow

Copy this checklist and check off items as you complete them:

- [ ] Step 1: ...
- [ ] Step 2: Validate ...
- [ ] Step 3: Only proceed when validation passes

1. Step 1 — do THIS because REASON.
2. Step 2 — run:

   ```bash
   python3 scripts/example.py --input INPUT --output OUTPUT
   ```

3. If validation fails, fix the issue named in the error and rerun.

## Defaults

Use DEFAULT_TOOL for the common case. For SPECIAL_CASE, use ALTERNATIVE instead.

## Gotchas

- Non-obvious fact the agent would otherwise get wrong.
- Another environment-specific correction.

## Examples

**Example 1**
Input: ...
Output: ...

**Example 2**
Input: ...
Output: ...

## Output template

Use this structure, adapting sections as needed:

```markdown
# [Title]
## Summary
## Details
```

## Source

Derived from [VIDEO TITLE](https://example.com/watch?v=SOURCE_VIDEO_ID).
This skill records a reusable procedure; it is not a transcript of the video.
```

## 15. Pre-publish checklist

Complete this before merging a skill to the public repo.

### Format and discovery

- [ ] Skill lives at `skills/<category>/<skill-name>/SKILL.md`
- [ ] `name` matches the directory, is 1–64 characters, kebab-case, no leading/trailing/consecutive hyphens, and does not contain XML tags or the reserved words `anthropic` / `claude`
- [ ] `name` is unique across the repository
- [ ] `description` is 1–1024 characters, third person for the "what", includes "Use when..." triggers and a boundary, and is front-loaded with keywords
- [ ] YAML frontmatter is valid (`skills-ref validate ./skills/<category>/<skill-name>` when the tool is available)
- [ ] `metadata.version`, `metadata.category`, and `metadata.source` are present and quoted as strings where needed
- [ ] `license` matches the repository license
- [ ] `compatibility` is included only if the skill truly needs a specific environment

### Instructions

- [ ] Skill is in English
- [ ] Body is under 500 lines and stays on what the agent would not already know
- [ ] Steps are imperative, with the reason where it matters
- [ ] Degrees of freedom match fragility (defaults, not menus; exact commands only where needed)
- [ ] Concrete examples are present, not only abstract advice
- [ ] Gotchas cover non-obvious failures
- [ ] Terminology is consistent
- [ ] No time-sensitive "before/after date" advice in the main path (legacy notes go under Old patterns)
- [ ] File references are relative, one level deep, and use forward slashes
- [ ] Bundled `scripts/`, `references/`, and `assets/` are listed in `SKILL.md` with when to use them
- [ ] Source video (or other source) is cited; no long verbatim transcript

### Scripts (if any)

- [ ] Non-interactive; `--help` works; structured stdout; useful errors
- [ ] Dependencies documented or declared inline; versions pinned
- [ ] Errors handled in the script; constants justified
- [ ] No Windows-style paths; no global package installs
- [ ] Destructive actions have a safe default or a confirmation/dry-run flag

### Security

- [ ] No secrets, tokens, or private data in any file
- [ ] Intent is obvious from the description; no hidden or adversarial instructions
- [ ] Network calls and URLs are explicit and point to the expected hosts
- [ ] Every bundled file has been read and matches the stated purpose

### Tests

- [ ] At least a few should-trigger and should-not-trigger prompts have been tried, including a paraphrase and a near-miss
- [ ] At least one realistic task was run with the skill and compared to a no-skill (or previous-version) baseline
- [ ] Widely used or easy-to-confuse skills also have a written eval set (`evals/evals.json`) and, ideally, a train/validation trigger set
- [ ] README category index will be updated when the skill is added

Checklist items are adapted from the [Specification](https://agentskills.io/specification), [Agent Skills playbook](https://agentskills.io/skill.md), [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions), [Evaluating skill output quality](https://agentskills.io/skill-creation/evaluating-skills), [Using scripts in skills](https://agentskills.io/skill-creation/using-scripts), and [Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise), plus the WatchnLearn repo policy in this document.
