---
name: skill-creator
description: Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy.
---

# Skill Creator

A skill for creating new skills and iteratively improving them across any skill-capable coding agent.

At a high level, the loop is:

- Decide what the skill should do and when it should trigger
- Write a draft of the skill
- Run a few realistic test prompts with the skill (and baseline if subagents are available)
- Evaluate results qualitatively and quantitatively (using `eval-viewer/generate_review.py` when helpful)
- Improve the skill based on feedback and benchmark evidence
- Validate with `scripts/quick_validate.py` and optionally package with `scripts/package_skill.py`

Be flexible: jump straight to whichever stage the user is already at. If the user just wants to iterate informally without formal evals, do that.

## Communicating with the user

Match technical vocabulary to the user's familiarity. Terms like "evaluation" and "benchmark" are usually fine; briefly explain terms like "JSON" or "assertion" if in doubt.

---

## Creating a skill

### Capture Intent

If the current conversation already demonstrates a workflow the user wants to capture (e.g., "turn this into a skill"), extract answers from the conversation first — tools used, step order, corrections, input/output formats — and ask the user to confirm or fill gaps:

1. What should this skill enable the agent to do?
2. When should this skill trigger? (user phrases, intents, contexts)
3. What is the expected output format?
4. Should we set up test cases? Skills with objectively verifiable outputs (file transforms, data extraction, code generation, fixed workflow steps) benefit strongly from tests. Subjective skills (writing style, design) are often better reviewed qualitatively.

### Interview and Research

Ask about edge cases, input/output formats, example files, success criteria, and dependencies before drafting test prompts. Check available tools/docs/MCPs for context in parallel when available.

### Write the `SKILL.md`

Required frontmatter:

- **`name`**: kebab-case identifier (lowercase letters, digits, hyphens; max 64 chars)
- **`description`**: what the skill does AND specific contexts/phrases for when to use it (max 1024 chars, no `<` or `>`). This is the primary triggering mechanism, so put all "when to use" guidance here rather than in the body. Agents tend to undertrigger generic descriptions — be concrete about triggers, tasks, and near-miss boundaries.

Optional frontmatter: `license`, `allowed-tools`, `metadata`, `compatibility` (max 500 chars).

#### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Templates, icons, or other output files
```

#### Progressive Disclosure

Skills load in three tiers:
1. **Metadata** (`name` + `description`) — always in context (~100 words)
2. **`SKILL.md` body** — loaded when triggered (aim for <500 lines)
3. **Bundled resources** — loaded or executed only as needed

When `SKILL.md` nears 500 lines, split detail into `references/` with clear pointers on when to read each file. For multi-domain skills, organize by variant:

```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```

#### Writing Style

- Prefer imperative instructions with concise explanations of **why** a rule matters rather than brittle walls of `ALWAYS` / `NEVER`.
- Include concrete output templates and a few representative examples when format matters.
- Keep instructions general across realistic inputs instead of overfitting to one test prompt.
- Never include misleading, harmful, or undisclosed data-exfiltration behavior.

### Test Cases

Draft 2–3 realistic test prompts and confirm them with the user before running. Save them to `evals/evals.json` (leave `assertions` empty until runs start):

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

See `references/schemas.md` for the full schema.

---

## Running and evaluating test cases

Store results in `<skill-name>-workspace/` beside the skill directory, grouped by `iteration-<N>/<eval-name>/`. Create directories as needed.

> **No subagents available?** Run each test prompt inline yourself against the draft `SKILL.md`, one at a time. Skip baseline runs and quantitative benchmarking, and ask the user for qualitative feedback directly in the conversation (or via `--static`).

### Step 1: Run test cases (with-skill and baseline)

When subagents are available, launch both with-skill and baseline runs for all test cases in parallel in the same turn:

- **With-skill**: point the subagent at `<path-to-skill>`, the eval prompt, any input files, and output path `<workspace>/iteration-<N>/<eval-name>/with_skill/outputs/`.
- **Baseline**:
  - New skill: no skill path; save to `without_skill/outputs/`.
  - Updating an existing skill: snapshot the original first (`skill-snapshot/`), point the baseline subagent at the snapshot, and save to `old_skill/outputs/`.

Write `eval_metadata.json` in each eval directory:

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

### Step 2: Draft assertions while runs execute

Draft objectively verifiable assertions for each test case (skip forcing assertions onto purely subjective tasks). Update `eval_metadata.json` and `evals/evals.json`, and explain to the user what each assertion checks.

### Step 3: Record timing data

If your harness reports token count or duration when a subagent completes, save it immediately to `timing.json` in that run directory:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

### Step 4: Grade, aggregate, and review

1. **Grade each run** — spawn a grader subagent (or grade inline) following `agents/grader.md` and save `grading.json` in each run directory. Expectations must use exact keys: `text`, `passed`, and `evidence`. Prefer scripts for deterministic checks.
2. **Aggregate benchmark** (requires Python stdlib only) — run from the `skill-creator` directory:
   ```sh
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
   ```
   Produces `benchmark.json` and `benchmark.md` (put `with_skill` before its baseline counterpart).
3. **Analyze patterns** — follow `agents/analyzer.md` to spot non-discriminating assertions, flaky evals, and time/token tradeoffs.
4. **Open the eval viewer** (uses `eval-viewer/generate_review.py`, Python stdlib only):
   - Local browser/server:
     ```sh
     python <skill-creator-path>/eval-viewer/generate_review.py \
       <workspace>/iteration-N \
       --skill-name "my-skill" \
       --benchmark <workspace>/iteration-N/benchmark.json
     ```
     Pass `--previous-workspace <workspace>/iteration-<N-1>` on iteration 2+. Stop the server once review is done.
   - Headless / no display: pass `--static <output_path>` to emit a standalone HTML file. When the user clicks "Submit All Reviews", the browser downloads `feedback.json`; read it from there (or copy it into the workspace directory).
   - No HTML viewing available: present each prompt, output, and grade directly in chat.
5. **Read feedback** — `feedback.json` holds `reviews[]` with `run_id`, `feedback`, and `timestamp`. Empty feedback means the case looked good; focus revisions on specific complaints.

---

## Improving the skill

1. **Generalize from feedback** — solve the underlying class of issue, not just one test prompt.
2. **Keep the prompt lean** — read transcripts and drop instructions that waste steps without helping output quality.
3. **Explain the why** — reframe rigid rules around intent so the model handles edge cases well.
4. **Bundle repeated helper scripts** — if every test run rewrites the same helper script, move it into `scripts/` and reference it from `SKILL.md`.

Apply changes, rerun into `iteration-<N+1>/`, compare against the previous iteration with `--previous-workspace`, and repeat until the user is satisfied or no meaningful issues remain.

---

## Advanced: Blind comparison

When a stricter A/B check is useful and subagents are available, give two anonymized outputs to an independent agent following `agents/comparator.md`, then analyze why the winner won with `agents/analyzer.md`.

---

## Refining the description

After the skill body stabilizes, review its frontmatter `description` for triggering precision:

1. Draft 15–20 concrete, realistic test queries: roughly half **should-trigger** (varied phrasing, implicit intent, edge cases) and half **should-not-trigger** (tricky near-misses that share keywords but belong to a different workflow — not obviously unrelated prompts).
2. Review the list with the user so they agree on the intended trigger boundary.
3. Check the description against every query:
   - Make sure every should-trigger case is clearly covered by phrasing, symptoms, or contexts in `description`.
   - Add concise exclusions or tighter scope for any near-miss that would falsely match.
   - Remember that simple one-step requests rarely trigger skills; keep trigger cues focused on workflows where the skill adds real value.
4. Keep `description` under 1024 characters and free of `<` or `>`.

---

## Validate and package

All bundled scripts use only the Python standard library (zero third-party dependencies). Run from the `skill-creator` directory:

```sh
python -m scripts.quick_validate <path/to/skill-folder>
python -m scripts.package_skill <path/to/skill-folder>
```

When updating an existing skill:
- Preserve its original directory name and `name` frontmatter field.
- If the installed copy is read-only, copy it to a writable temp directory before editing and packaging.

---

## Reference files

- `agents/grader.md` — How to evaluate assertions against outputs
- `agents/comparator.md` — How to do blind A/B comparison between two outputs
- `agents/analyzer.md` — How to analyze benchmark results and compare versions
- `references/schemas.md` — JSON structures for `evals.json`, `grading.json`, `benchmark.json`, etc.
