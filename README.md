# Skills for coding agents

Personal skill collection, one universal `skills/` directory consumed by any
harness: Claude Code, Codex, OpenCode, or any skill-capable agent.

## Claude Code

```
/plugin marketplace add umichan0621/skills
```

```
/plugin install umichan-skills@umichan0621
```

Claude Code discovers `skills/*/SKILL.md` natively from the plugin root
(`.claude-plugin/` holds the manifests).

## Codex

```sh
codex plugin marketplace add umichan0621/skills
codex plugin add umichan-skills@umichan0621
```

Codex reads `.agents/plugins/marketplace.json` and `.codex-plugin/plugin.json`,
which point at the same `./skills/` directory.

## OpenCode

```sh
opencode plugin add github:umichan0621/skills
```

Or in `opencode.json` (project or `~/.config/opencode/opencode.json`), by git
spec — the form that works without an npm install:

```json
{ "plugins": ["github:umichan0621/skills"] }
```

From a checkout, shared across projects (the entry must be the
`.opencode/plugins` directory, not a file):

```json
{ "plugins": ["/abs/path/to/skills/.opencode/plugins"] }
```

Opening this repo itself in OpenCode needs no entry: it auto-discovers
`.opencode/plugins/index.js`.

## Any other skill-capable agent

Point your agent at this repo's `skills/` directory (or copy the skill
folders you want into its skills path) — every `<id>/SKILL.md` is
frontmatter (`name`, `description`) plus body, the format the major
harnesses share.

## Skills

| Skill | What it does |
| ----- | ------------ |
| `debug` | Find root cause before proposing or writing any fix |
| `design` | Run a design conversation before building open-ended changes |
| `find-skills` | Discover and install skills from the open skills ecosystem |
| `frontend-design` | Production-grade frontend UI with distinctive design |
| `git-commit` | Commit messages to this repo's standard |
| `git-release` | Cut Git releases: version resolution, bilingual notes, tag push, GitLab/Gitea Release |
| `gitlab-mr` | Draft GitLab MRs from the actual branch diff via the REST API |
| `humanize-chinese` | Detect and rewrite AI-like Chinese text (去AI味, academic AIGC reduction, style conversion) |
| `plan` | Write and execute task-by-task implementation plans from an approved design |
| `skill-creator` | Create and improve skills |
| `verify` | Require fresh verification evidence before claiming work is done, fixed, or passing |

## Develop

```sh
npm test
```
