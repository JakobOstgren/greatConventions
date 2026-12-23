# Git

How to use git: how branches are named and used, and how commit messages are written. Read section 1–2 before you create a branch, and section 3 before your first commit in a session.

## Contents

- [1. Branch names](#1-branch-names)
  - [1.1 Format](#11-format)
  - [1.2 Guidelines](#12-guidelines)
  - [1.3 Examples](#13-examples)
- [2. Working with branches](#2-working-with-branches)
  - [2.1 Choose a branching strategy](#21-choose-a-branching-strategy)
  - [2.2 Merging tips](#22-merging-tips)
- [3. Commits](#3-commits)
  - [3.1 Format](#31-format)
  - [3.2 Guidelines](#32-guidelines)
  - [3.3 Examples](#33-examples)

## 1. Branch names

### 1.1 Format

Name branches after [Conventional Branch](https://conventionalbranch.org/), a short specification for branch names. A branch name has a type, a slash and a description:

```text
<type>/<short-description>
```

- **type** says why the branch exists:
  - `feature/` — new functionality, such as a new table, measure, report page, pipeline or command.
  - `fix/` — a bug fix.
  - `hotfix/` — an urgent fix that has to go to production right away.
  - `release/` — preparing a release, named by version, e.g. `release/v1.2.0`.
  - `chore/` — maintenance: dependencies, config, documentation.
- **short-description** is 2–5 words that say what the branch does.
- **No work item id.** Commits link to the work item instead, as [section 3](#3-commits) describes, which keeps branch names short.

Long-lived branches such as `main`, and `develop` or `dev` if the repo has one, keep their plain names. The format applies only to the short-lived branches you create for a change.

### 1.2 Guidelines

- **Use lower case.** Upper case is technically supported, but Windows + Git + branch casing differences can create confusing situations, and it causes problems with commands where you reference the branch name explicitly.
- **Only letters a–z, digits and hyphens.** No spaces, underscores or other special characters, and no å, ä, ö. Dots are allowed only for version numbers.
- **One hyphen between words.** No double hyphens, and no hyphen at the start or end.
- **Leave the repository name out.** The branch already lives in the repository, so `feature/release-variables`, not `feature/example-sales-pipeline-release-variables`.

### 1.3 Examples

Good:

```text
feature/add-customer-segmentation
fix/null-values-in-revenue
chore/bump-sdk-version
release/v1.2.0
chore/update-gitignore
```

Avoid:

```text
Feature/Add-Login          # upper case
feature-name               # no type
fix/header_bug             # underscore
feature/new--login         # double hyphen
feature/ändra-mått         # å, ä, ö
```

## 2. Working with branches

### 2.1 Choose a branching strategy

Keep it simple. A complex branching model adds overhead without much benefit in most BI and data projects. Choose one of the strategies below and state it in the repo's README or `CLAUDE.md`, for example: "Branching strategy: branches and pull requests."

| Strategy | Use when | How it works |
| --- | --- | --- |
| **Straight to main** | One developer works in the repo. | Commit directly to `main`. Use a short-lived branch only for a large or risky change that needs separate testing. No pull requests. |
| **Branches and pull requests** | Two or more developers work in the repo. | Every change goes in a short-lived branch and is merged to `main` through a pull request that someone else reviews. Protect `main` so that nobody can push to it directly. |

### 2.2 Merging tips

- **Git does not see a squash-merged branch as merged.** `git branch --merged` will not list it; check that its pull request is completed before you delete it.

## 3. Commits

How to write commit messages.

### 3.1 Format

Write commit messages after [Conventional Commits](https://www.conventionalcommits.org/), a short specification that makes history easy to scan and filter:

```text
<type>(<scope>): <summary>

<body: why, when the summary is not enough>

Refs: #123
```

- **type** says what kind of change it is: `feat` for new functionality, `fix` for a bug fix, `docs`, `test`, `refactor` for a change that keeps the behavior, `build` for the build system, dependencies and pipelines, or `chore` for other maintenance.
- **scope** is optional: the area, folder or command the change touches, e.g. `gold`, `pipeline`, `refs`.
- **summary** says what the commit does.

### 3.2 Guidelines

- **Write in English, in the imperative**: "add", "fix", "remove", not "added" or "fixes". Lower case after the colon, no full stop, at most about 70 characters.
- **Explain why in the body** when the summary is not enough. The diff shows what changed; the message is the only place that can say why.
- **One logical change per commit.** Split unrelated changes into separate commits.
- **Link the work item with a footer**: `Refs: #123`. Keep the id out of the summary line. Azure Boards and GitHub link a commit to the work item when its message mentions `#` and the id.
- **Leave out AI attribution.** An AI agent does not add a co-author line such as `Co-Authored-By`, a "Generated with" line or any other tool attribution to a commit message, pull request or review comment unless the user explicitly asks for it.

### 3.3 Examples

Good:

```text
feat(gold): add customer segmentation to DimCustomer
fix(refs): keep bookmark ids when a page is renamed
docs: explain the release flow in the README
build: pin markdownlint-cli2 to 0.24.0
```

Avoid:

```text
Fixed stuff                     # no type, past tense, says nothing
feat: Added new table.          # past tense, capital letter, full stop
fix(#123): null values          # work item id in the summary
WIP                             # not a logical change
```
