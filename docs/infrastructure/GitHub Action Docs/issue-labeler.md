# Issue Labeler — Label Issues from a YAML Block

> The Issue Labeler reads a `labels:` list from a fenced YAML code block in an issue body and applies those labels to the issue automatically. If the issue has no YAML block (or no `labels:` key), the workflow skips without error.

## Table of Contents

- [Overview](#overview)
- [How it works](#how-it-works)
- [Writing the YAML block](#writing-the-yaml-block)
- [Full lifecycle — step by step](#full-lifecycle--step-by-step)
- [Workflow: issue-labeler.yml](#workflow-issue-labeleryml)
  - [Triggers](#triggers)
  - [Concurrency](#concurrency)
  - [Permissions](#permissions)
  - [Job configuration](#job-configuration)
  - [Script breakdown](#script-breakdown)
- [Flow diagram](#flow-diagram)
- [Where results show up](#where-results-show-up)
- [Configuration reference](#configuration-reference)
- [Edge cases & safety](#edge-cases--safety)
- [What Issue Labeler is NOT](#what-issue-labeler-is-not)
- [Relationship to PR Labeler](#relationship-to-pr-labeler)
- [Future enhancements](#future-enhancements)

---

## Overview

Issue labels used to be applied by hand by a maintainer after an issue was opened. The feature request template only listed the available labels as text, so nothing acted on them and new issues often sat unlabeled.

The Issue Labeler lets the issue author declare labels inside the issue itself, as a YAML code block. The workflow reads that block when the issue is opened or edited and applies the labels.

| Without Issue Labeler | With Issue Labeler |
|---|---|
| A maintainer labels each issue manually | Labels declared in the issue body are applied automatically |
| Issues stay unlabeled until someone notices them | Labels appear seconds after the issue is opened |
| Template label list is documentation only | Template contains an editable YAML block that drives the labels |

Unlike [PR Labeler](pr-labeler.md), which labels by changed file paths using `actions/labeler`, this workflow has no config file. All logic lives in a single inline `actions/github-script` step.

---

## How it works

One file:

```
.github/workflows/issue-labeler.yml   ← trigger + all parsing logic (inline JavaScript)
```

A companion change makes the feature usable: `.github/ISSUE_TEMPLATE/feature_request.md` contains a single editable YAML block in its `## Labels` section, pre-filled with `enhancement`.

The workflow:

1. Reads `context.payload.issue.body` inside JavaScript (the body is never interpolated into a shell command)
2. Finds the **first** fenced `yaml` / `yml` block
3. Parses the `labels:` key (list form or inline-array form)
4. Fetches the repository's existing labels and keeps only the requested names that already exist (case-insensitive)
5. Calls `github.rest.issues.addLabels` with the matching labels

---

## Writing the YAML block

The block must be a fenced code block tagged `yaml` or `yml`. Two forms of `labels:` are supported.

**List form**

````markdown
```yaml
labels:
  - enhancement
  - good first issue
```
````

**Inline form**

````markdown
```yaml
labels: [enhancement, infrastructure]
```
````

Rules:

- Only the **first** YAML block in the issue body is read. Later blocks are ignored.
- The block must contain a top-level `labels:` key. Other keys in the block are ignored.
- Surrounding single or double quotes on a label name are stripped.
- Label names with spaces (`good first issue`) are fine in list form without quotes.
- Fences tagged anything else (` ```text `, ` ```bash `, or untagged ` ``` `) are not matched, so ordinary code samples elsewhere in an issue do not interfere.

---

## Full lifecycle — step by step

```mermaid
sequenceDiagram
    participant User as Issue author
    participant GH as GitHub
    participant GHA as GitHub Actions
    participant Runner as ubuntu-latest runner
    participant Script as actions/github-script@v7
    participant Issue as Issue

    User->>GH: Open or edit an issue
    GH->>GHA: Fire issues event (opened / edited)
    GHA->>GHA: Concurrency check (group: issue-labeler-<issue number>)
    Note over GHA: Cancels an older in-progress run<br/>for the same issue, if any
    GHA->>Runner: Provision runner (timeout: 5 min)
    Runner->>Script: Run inline script

    Script->>Script: Read issue body from event payload
    alt No ```yaml block
        Script-->>Runner: Log "No YAML block found" and exit
    else YAML block found
        Script->>Script: Parse labels (list or inline form)
        alt No labels parsed
            Script-->>Runner: Log "no labels key found" and exit
        else Labels parsed
            Script->>Issue: List the repository's existing labels
            Script->>Script: Keep only requested labels that exist (case-insensitive)
            alt Some requested labels do not exist
                Script-->>Runner: Warning listing the ignored labels
            end
            alt No requested label exists
                Script-->>Runner: Log "nothing to apply" and exit
            else At least one exists
                Script->>Issue: issues.addLabels(existing labels only)
                alt API call succeeds
                    Issue-->>Script: Labels attached
                else API call fails
                    Script-->>Runner: Log warning (step still succeeds)
                end
            end
        end
    end
```

---

## Workflow: issue-labeler.yml

### Triggers

```yaml
on:
  issues:
    types: [opened, edited]
```

| Event type | When it fires |
|---|---|
| `opened` | A new issue is created |
| `edited` | The issue title or body is edited |

`edited` matters because an author may add or change the YAML block after creating the issue.

### Concurrency

```yaml
concurrency:
  group: issue-labeler-${{ github.event.issue.number }}
  cancel-in-progress: true
```

Runs are grouped per issue number. If an issue is edited twice in quick succession, the older in-progress run is cancelled in favor of the newer one. Different issues never block each other.

### Permissions

```yaml
permissions:
  issues: write
```

`issues: write` is the only scope requested, which is enough to add labels. No repository contents are read, so `contents: read` is not needed.

### Job configuration

```yaml
jobs:
  label:
    runs-on: ubuntu-latest
    timeout-minutes: 5
```

A single job with a single step. No checkout, install, or build is performed. The 5-minute timeout is generous, since the step normally finishes in seconds.

### Script breakdown

The step uses `actions/github-script@v7`, which injects `context`, `github` (an authenticated Octokit client), and `core` into the inline script.

**1. Read the body**

```js
const body = context.payload.issue.body ?? '';
```

An issue with an empty description has a `null` body, so it falls back to an empty string.

**2. Extract the first YAML block**

```js
const yamlBlock = body.match(/```ya?ml\s*\n([\s\S]*?)\n```/i)?.[1];
if (!yamlBlock) {
  core.info('No YAML block found in issue body — skipping label application.');
  return;
}
```

The regex matches ` ```yaml ` or ` ```yml ` (case-insensitive) and captures everything up to the next closing fence, lazily, so only the first block is captured. No match means the workflow logs and exits normally. This is the "skip if no YAML" behavior.

**3. Parse `labels:`**

```js
const listMatch   = yamlBlock.match(/^labels:\s*\n((?:[ \t]*-[ \t]+\S.*\n?)*)/mi);
const inlineMatch = yamlBlock.match(/^labels:\s*\[([^\]]*)\]/mi);
```

| Form | Example | Handling |
|---|---|---|
| List | `labels:` followed by `  - bug` lines | Split on newlines, strip the leading `- ` and surrounding quotes |
| Inline | `labels: [bug, infra]` | Split on commas, strip surrounding quotes |

List form is tried first; inline form is the fallback. Empty entries are filtered out. If nothing is parsed, the workflow logs `YAML block present but no labels key found — skipping.` and exits.

This is a targeted regex parse, not a full YAML parser. It handles the two shapes above. Other valid YAML spellings of the same data (for example, a list indented in an unusual way or a multi-line flow sequence) may not be recognized.

**4. Filter against the repository's labels and apply**

```js
const existing = await github.paginate(github.rest.issues.listLabelsForRepo, {
  owner: context.repo.owner,
  repo: context.repo.repo,
  per_page: 100,
});
const byLowerName = new Map(existing.map(l => [l.name.toLowerCase(), l.name]));

const valid = new Set();
const unknown = [];
for (const name of labels) {
  const match = byLowerName.get(name.toLowerCase());
  if (match) valid.add(match);
  else unknown.push(name);
}

await github.rest.issues.addLabels({
  owner: context.repo.owner,
  repo: context.repo.repo,
  issue_number: context.issue.number,
  labels: [...valid],
});
```

GitHub's add-labels call creates any label that does not exist yet (confirmed by testing this workflow), so a typo such as `enhancment` would silently create a new label. To prevent that, the script first lists every label in the repository and keeps only the requested names that already exist. Matching is case-insensitive, and the label's canonical spelling from the repo is what gets applied.

- Names that do not exist are skipped, and one `core.warning` lists them: `Ignoring labels that do not exist in this repository: ...`
- If none of the requested labels exist, the script logs `No requested label exists...` and exits without calling `addLabels`.
- Labels that do exist are still applied even when other names in the same block are unknown.

The label listing and the `addLabels` call share one `try/catch`. On an API error, the script emits `core.warning` and the step still finishes successfully, so an API failure never turns the run red.

---

## Flow diagram

```mermaid
flowchart TD
    A["Issue opened or edited"] --> B["Concurrency group check"]
    B -->|"Older run for same issue"| C["Cancel previous run"]
    B -->|"No older run"| D["Provision ubuntu-latest runner"]
    C --> D

    D --> E["Read issue body from event payload"]
    E --> F{"First yaml/yml block found?"}
    F -->|"No"| G["Log skip message and exit"]
    F -->|"Yes"| H["Parse labels key"]
    H --> I{"Any labels parsed?"}
    I -->|"No"| J["Log skip message and exit"]
    I -->|"Yes"| N["List repository labels, keep names that exist"]
    N --> O{"Any requested label exists?"}
    O -->|"No"| P["Warn about ignored names and exit"]
    O -->|"Yes"| K["issues.addLabels (existing labels only)"]
    K -->|"Success"| L["Labels visible on issue"]
    K -->|"Error"| M["Warning annotation, step still passes"]
```

---

## Where results show up

| Location | What appears |
|---|---|
| Issue sidebar ("Labels" section) | The labels declared in the YAML block |
| Issue list view | Label badges next to the issue title |
| Actions tab → `Issue Labeler` run → `Apply labels from YAML block` step | `Applying labels: ...`, a skip message, or warning annotations |

Labels applied this way behave like manually added labels.

---

## Configuration reference

| Setting | Value | Source |
|---|---|---|
| Workflow name | `Issue Labeler` | `name` |
| Trigger events | `issues`: `opened`, `edited` | `on.issues.types` |
| Runner | `ubuntu-latest` | `jobs.label.runs-on` |
| Job timeout | 5 minutes | `timeout-minutes` |
| Permissions | `issues: write` | `permissions` |
| Concurrency group | `issue-labeler-<issue number>`, cancel in progress | `concurrency` |
| Action | `actions/github-script@v7` | step `uses` |
| Block matched | First ` ```yaml ` or ` ```yml ` fence, case-insensitive | script regex |
| Supported `labels:` shapes | List form and inline `[a, b]` form | script regexes |
| API calls | `issues.listLabelsForRepo` (paginated), then `issues.addLabels` | script |
| Unknown label names | Ignored with a warning; never created | script |

---

## Edge cases & safety

**No YAML block**
The workflow logs `No YAML block found in issue body — skipping label application.` and exits successfully. Issues created without the template, bug reports, and blank issues are unaffected.

**YAML block without `labels:`**
Logs a skip message and exits successfully. Other keys in the block are ignored.

**Only the first YAML block is read**
If an issue contains several YAML blocks, anything after the first is ignored. This is why `feature_request.md` contains exactly one YAML fence. Adding an example YAML block above the editable one in the template would make the example the block that gets read.

**Unknown labels are ignored, not created**
GitHub's add-labels endpoint creates labels that do not exist (confirmed by testing this workflow). To keep typos and arbitrary names from polluting the repository's label list, the workflow lists the repo's labels first and applies only the names that already exist. Each ignored name is reported in a single `Ignoring labels that do not exist in this repository: ...` warning annotation on the step. Creating a new label is a deliberate maintainer action in the repo's label settings. Keep the names in the template's "Available" list in sync with the repository's label list. Matching is case-insensitive.

**`edited` re-applies labels**
Every body or title edit re-runs the workflow and calls `addLabels` again. The call is additive. A label a maintainer removed by hand will be re-added the next time the issue is edited while the YAML block still lists it. Remove the entry from the block as well to make the removal stick.

**Labels are never removed**
The workflow only adds. Deleting an entry from the YAML block does not remove the label that was already applied.

**Anyone who can open an issue can request existing labels**
The block is written by the issue author, so a contributor can request any label that already exists in the repository, including ones like `good first issue` or `help wanted`. They cannot create new labels through this workflow. Labels here are organizational, not a trust signal, so do not build automation that treats them as maintainer-approved.

**Injection safety**
The issue body is read from `context.payload` inside JavaScript and is only ever used as data (regex input and an API argument). It is never interpolated into a `run:` shell step, which avoids the classic GitHub Actions script-injection pattern.

**Forks**
The `issues` event runs in the context of the base repository, so issues opened by users without write access are handled with the repository's own `GITHUB_TOKEN`.

**Concurrency and rapid edits**
A newer edit cancels an in-flight run for the same issue. The newer run re-parses the latest body, so the final state reflects the latest edit.

---

## What Issue Labeler is NOT

- It is **not** a triage or approval system. It applies whatever the author lists.
- It does **not** remove labels, even if the YAML block changes.
- It does **not** create labels. Names that are not already in the repository are ignored with a warning.
- It does **not** run on pull requests. Use [PR Labeler](pr-labeler.md) for that.
- It does **not** parse arbitrary YAML. It recognizes the `labels:` list and inline-array shapes only.
- It does **not** read other keys from the block (assignees, milestone, and so on).

---

## Relationship to PR Labeler

| | Issue Labeler | PR Labeler |
|---|---|---|
| File | `.github/workflows/issue-labeler.yml` | `.github/workflows/pr-labeler.yml` |
| Config file | None (logic inline) | `.github/labeler.yml` |
| Event | `issues` (`opened`, `edited`) | `pull_request` (`opened`, `synchronize`, `reopened`) |
| Label source | YAML block written by the author | Glob match on changed files |
| Mechanism | `actions/github-script@v7` + `addLabels` | `actions/labeler@v5` |
| Permissions | `issues: write` | `contents: read`, `pull-requests: write` |

The two are independent. A PR is never processed by Issue Labeler, and an issue is never processed by PR Labeler.

---

## Future enhancements

| Enhancement | When to add |
|---|---|
| Validate against a fixed allow-list (in addition to "label exists in repo") | If only a subset of existing labels should be requestable from issue bodies |
| Use a real YAML parser (for example `js-yaml`) | If more `labels:` spellings or additional keys need to be supported |
| Support `bug_report.md` with its own YAML block | If bug reports should also be labeled from the body |
| Remove labels that are no longer in the block | If the block should be the single source of truth for an issue's labels |
| Restrict to maintainers (check `author_association`) | If label requests from non-collaborators become a problem |
