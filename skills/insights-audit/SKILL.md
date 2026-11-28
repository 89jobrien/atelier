---
name: insights-audit
description:
  Use when the user runs "/insights-audit", asks to "validate the insights report", "audit
  the report against my projects", "check what the report got wrong", "patch the insights
  report", or wants to cross-check an /insights-generated HTML report against actual GitHub
  repos and local project directories.
model: sonnet
effort: medium
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Edit
---

# insights-audit

Cross-check an `/insights`-generated HTML report against the user's GitHub repos and local
`~/.claude/projects/` directories. Flag inaccuracies, undercounting, numeric inconsistencies,
sycophantic language, and suggestions that the user's existing setup already covers. Then place
each finding inline, next to the section it refers to, on every run.

## Shell rules

The Bash tool runs behind a hook that blocks `ls`, `cat`, `find`, `2>/dev/null` and `&&`
chains. Follow these rules:

- List directories and match files with the Glob tool.
- Wrap pipelines in `nu -c '...'`, for example
  `nu -c 'gh repo list 89jobrien --limit 1000 --json name,isPrivate | from json | ...'`.
- Use one Bash call per command. Do not chain commands with `&&` or `;`.
- Send independent reads in the same response so they run in parallel.

## Workflow

### 1. Locate the report

If the user gives a path, use it. Otherwise Glob `~/.claude/usage-data/report-*.html` and pick
the most recent file. The timestamp in the name sorts lexically. If no dated file exists, fall
back to `~/.claude/usage-data/report.html`. If neither exists, stop and tell the user.

Note the generation date from the filename. Step 5 compares it with the dates in the report.

### 2. Collect ground truth

Determine the GitHub username with `gh api user --jq .login`. If that fails, fall back to
`git config --global user.name`.

Then, in parallel:

1. List repos with a limit above the account size, so the list is complete:
   `nu -c 'gh repo list <user> --limit 1000 --json name,isPrivate | from json | each { |r| $"($r.name)\t(if $r.isPrivate { "private" } else { "public" })" } | str join (char nl)'`
2. Glob `~/.claude/projects/*`.

Entries under `~/.claude/projects/` are encoded paths, not project names. `-Users-joe-dev-crux`
encodes `/Users/joe/dev/crux`. Project names can contain dashes, so do not split on dashes.
Instead, a directory belongs to a repo when its encoded name ends with `-<repo>`
(case-insensitive). Treat home-level and dot-directory entries, such as `-Users-joe` and
`-Users-joe--config`, as non-project entries.

### 3. Extract report claims

Read the report and extract:

- **Project areas**: names and session counts from `.project-area` blocks.
- **Attributed tools and repos**: any name the report describes as built, created, owned, or
  "your".
- **Statistics**: the subtitle, the stats row, and figures in the narrative and at-a-glance
  sections.
- **Suggestions**: every CLAUDE.md addition, feature, hook, skill, headless example, usage
  pattern, and horizon item. Step 7 checks each one.
- **Sycophantic language**: see step 6.
- **Anchors and nav links**: every `id="section-..."` and `href="#section-..."`. Anchor ids
  must stay stable when headings change.

Record each claim with its location so step 9 can edit it.

### 4. Validate each claim

For each attributed tool or repo:

1. Match it against the GitHub list, case-insensitively and treating `_` and `-` as equal.
   Report **confirmed public**, **confirmed private**, or **not on GitHub**.
2. If it is not on GitHub, match it against the local project suffixes from step 2. A match
   means **local only**.
3. If it is still unmatched, Glob `~/dev/*/crates/<name>/Cargo.toml` and
   `~/dev/*/*/crates/<name>/Cargo.toml` for a workspace crate before marking it missing.
4. Tools that are clearly third-party (installed via `cargo install`, `npm install`, or
   `brew install`) are **misattributed**. See Notes.

Check for undercounting. Group local directories and GitHub repos by shared prefix
(for example `maestro`, `maestro-ao`, `maestro-dev`). A family with several active members
that the report collapses into one area, or omits, is an undercount.

Check for near-miss names. If the report names something with no exact match, find the
closest repo and mark the claim **unverified**, not missing. Example: `fraud_finder` against
the repo `fraude`.

### 5. Check numbers

Compare the report's figures with each other and with ground truth:

- Session counts across project areas should sum to the analyzed session count, or the
  report should explain the gap.
- The subtitle's date range should end on or before the report's generation date.
- Duration claims ("N days") should match the date range.
- Totals such as commit counts should appear in the stats row, or be marked as estimates.
- A figure that cannot be reproduced from the report or local data is **unverified**, not
  wrong.

### 6. Check for sycophancy

Scan the full text, including headings, nav links, and at-a-glance links, for:

- Superlatives: "impressive", "sophisticated", "remarkable", "remarkably", "superpower",
  "power user", "genuinely", "beautifully", "industrial-scale"
- Second-person flattery: "You've built an impressive...", "Your workflow is remarkably..."
- Inflated framing: "autonomous execution engine", "high-throughput contributor",
  "high-trust delegator"
- Headings that praise instead of describe: "Impressive Things You Did"

For each hit, draft a plain replacement that states the same fact and describes what happened,
not what it says about the user.

### 7. Check each suggestion against the local setup

A suggestion is only useful if the user's setup does not already cover it. For each suggestion
recorded in step 3, check:

1. `~/.claude/settings.json`: hooks and permissions that already enforce the rule.
2. `~/.claude/hooks/`: scripts that already block or gate the behavior, such as a commit gate.
3. `crs probe "<command>"` for every command the suggestion blocks or allows. Run each probe
   with `nu -c`. A command the probe already blocks is covered by an existing rule.
4. `~/.claude/commands/*.md` and the installed skill list: confirm each named command or skill
   exists. A name that is not installed is **not present**.
5. `~/.claude/CLAUDE.md`, the project CLAUDE.md files the suggestion would touch, and
   `~/.claude/projects/<encoded>/memory/`.

Give each suggestion one verdict:

- **Covered**: name the rule, hook, command, or skill that does it.
- **Partly covered**: say what is new.
- **Conflicts**: name the rule it would break, and the repo or workflow affected.
- **Not present**: the suggestion names something that does not exist.
- **Valid as written**: none of the above applies.

Prefer extending an existing rule, such as a coursers rule, over adding a second hook that
overlaps it. Keep the verdict and its evidence for step 9.

### 8. Produce the audit

Print this structure to stdout. Use plain ASCII only.

```text
## Insights Audit

### Misattributed tools
- <tool>: report says authored, but <evidence it's third-party>

### Undercounted projects
- <project-family>: N directories in ~/.claude/projects/, collapsed to M in report

### Missing projects
- <repo>: on GitHub, not surfaced in any report area

### Unverified references
- "<claim>": <closest match and why it is not confirmed>

### Numeric inconsistencies
- <figure A> vs <figure B>: <what disagrees>

### Sycophantic language
- "<original phrase>" -> "<plain replacement>"

### Suggestion checks
- <suggestion>: <verdict>, <evidence>

### Confirmed accurate
- <item>: <evidence>
```

Omit any section that has no findings, except "Confirmed accurate", which should always appear.

### 9. Place findings inline (automatic)

Patch on every run. Do not wait for confirmation. Never collect findings in one block at the
bottom of the report: each finding goes next to the section it checks.

1. Put each finding in a `<div class="audit-note" id="audit-<topic>">` directly after the
   element it checks. The id is a short kebab-case slug, such as `audit-work-undercount`. The
   validation index in item 6 below links to these ids:
   - Claim and number findings: after the content of the section that makes the claim.
   - Language findings: after the at-a-glance block or the section heading they affect.
   - Suggestion verdicts from step 7: directly after the suggestion's card.

   Start each note with `<strong>Audit, <topic>:</strong>`, then state the finding, the
   evidence, and the fix in one short paragraph.

2. Before each replacement, count the matches. Phrases can repeat across cards, so the same
   sentence may appear in both the at-a-glance block and a detail card. Use Edit with
   `replace_all` only when every occurrence should change. Otherwise include enough surrounding
   text to make the match unique.

3. Replace sycophantic text in place. Change link text and headings, but keep anchor ids
   unchanged so nav and at-a-glance links keep working.

4. Fix misattributed tool descriptions in place.

5. Fix numeric inconsistencies only when the correct value is known. Otherwise leave a note.

6. Replace the validation section (`id="section-validation"`) with a short index. It holds one
   card that links to each note by its anchor and does not repeat the findings. If the section
   exists, replace it instead of appending a second one.

7. Keep the nav link to `#section-validation` inside `.nav-toc`. Add one if none exists.

8. Make sure the report's `<style>` contains the `.audit-note` rule. The rule is in
   `audit-note.css` in this skill's directory. Insert it before `</style>` if it is missing.

9. Read the file back and check that the edits landed and that section tags are balanced.

### 10. Render the report

Run this step after every patch. The audit always patches, so this step always runs.

1. Apply the styles from this skill's base directory:
   - Dark theme. Read `dark-mode.css`. The report always renders dark, whatever the OS setting.
     Use only this file for dark styling: do not add a `prefers-color-scheme` block, because it
     makes the report light on a light OS.
     - If the report has no line containing `Dark theme override`, insert the file's contents
       immediately before the report's `</style>` line.
     - If the marker is already present, replace the old block (from the marker line through the
       line before `</style>`) with the file's current contents.
       Grep for `Dark theme override` afterwards and confirm it matches exactly once.
   - Audit notes. Read `audit-note.css`. Use the same insert-or-replace rule with the marker
     `Audit notes.`, and confirm it matches exactly once.
2. Check the patched file with Grep before opening it:
   - `id="section-validation"` appears exactly once.
   - `href="#section-validation"` appears at least once, in the nav.
   - Every `href="#audit-` link has a matching `id`.
   - No `<section` or `<div` tag is left unclosed. Grep counts of `<div` and `</div>` should match.
     If a check fails, fix the HTML and check again. Do not open a broken report.
3. Open the file in the default browser with `nu -c '^open <path>'`. Plain `open` in nushell
   prints the file's contents to the terminal instead of launching the browser.
4. Report the path and say whether it opened. On a non-macOS machine, print the path and skip
   the launch.

Do not commit the report. The usage-data directory is not a git repo.

## Notes

- `rustqual`, `cargo-nextest`, `cargo-deny`, `cargo-machete` and similar tools installed via
  `cargo install` are third-party unless a GitHub repo exists under the user's account.
- An entry under `~/.claude/projects/` proves session activity, not authorship.
- Private repos on GitHub confirm authorship. Absence from GitHub does not disprove it: the
  project may be local-only, unpublished, or a crate inside another workspace.
- Search workspace `crates/` directories before marking a tool missing. Example: `insightx`
  is `checkup/crates/insightx/`, not a top-level repo.
- The validation section is an index of the audit notes. On a re-run, update the index and the
  notes in place rather than adding duplicates.
