# Documentation

How to structure and maintain a repository's documentation: READMEs, guides and conventions. Read it before you write a new document or make a bigger change to an existing one. For how to write the text itself, follow [Writing](Writing.md).

## Contents

- [1. Language and format](#1-language-and-format)
- [2. Content](#2-content)
- [3. Where documentation lives](#3-where-documentation-lives)
- [4. Keeping the documentation current](#4-keeping-the-documentation-current)
- [5. Checking the Markdown](#5-checking-the-markdown)

## 1. Language and format

- **Write in the repo's chosen language**, as stated in its README, and use English if the README does not say. Keep to it even when the work is discussed or the instructions are given in another language, so that the documentation stays in one language.
- **Write each paragraph or list item on one line.** Do not add your own line breaks to keep lines short; the Markdown viewer wraps the text to fit the screen. Hard-coded breaks make the source harder to edit and make diffs noisier, because one changed word can move many lines. Start a new line only where Markdown needs one, such as a new paragraph, list item, heading or table row.

## 2. Content

- **Write for a beginner in the topic, not in the field.** Assume the reader has never used the tool or seen the folder. Start with what it is and why it matters, in plain words, before any file names, settings or code. Explain what is new to the intended reader, such as a migration concept, but not the basics of the field, such as what a gateway is. Name the intended reader in the introduction when it is not a beginner.
- **Go from simple to detailed.** Order a document roughly like this: what it is, how to get started, how to use it, where to learn more, and last how it works under the hood and how to contribute. A reader should be able to stop after any section and still have got something useful.
- **Explain new concepts in a predictable order.** Before writing, verify both what the technology means in its official documentation and how this repository actually uses it. Keep those separate: explain the reader's problem first, define the concept in plain language, give one small example, then describe where it appears in this project and what the reader needs to do. Name the actual notebook, job, file or data involved instead of vague labels such as "solution" or "shared helper". Do not imply that something happens automatically unless the code or configuration confirms it.
- **Describe the general pattern first.** Explain how a shared solution or capability is meant to work in general. Do not organize general documentation around one specific use case or try to list every possible use case; include a focused example only when it clarifies the pattern, and label it as an example.

## 3. Where documentation lives

Documentation has two homes, and each fact should live in only one of them. Other places link to it instead of repeating it.

- **`docs/`** holds everything that is not tied to a single folder: how the team works, architecture, onboarding, conventions, how-to guides and domain knowledge. Conventions live in `docs/conventions/`. If you are unsure, put it here.
- **A folder README** says only what is in that folder: one or two sentences about what the folder is for, then a table of the files or subfolders with one line each. Azure DevOps and GitHub show the README when someone browses the folder, so it is the right place for a quick map. Link to `docs/` for anything longer.
- **Plans are not documentation.** A plan, an idea or an open question is a work item in the repo's tracker, not a `TODO` in the code or a list in a document.
- **A temporary plan may keep its own todo list** when the work spans several repositories or teams and the plan is retired afterwards, such as a migration handoff. List open items first, in the order they should be done, and completed items after them as history. Record what was done and where, such as a branch or commit, so that the history can be followed without the conversation it came from. When the work is done, move what is still true into the documentation and remove the plan.

Do not put history, process descriptions or long explanations in a folder README. If a README would only say one thing, consider whether that sentence belongs in `docs/` or in the parent folder's README instead.

`CLAUDE.md` or `AGENTS.md` in the repo root is not a documentation page: it holds the working rules for AI agents and points to `docs/` for the details.

## 4. Keeping the documentation current

- **A change is not done until the documentation matches it**, in the same pull request as the code, whether a person or an AI agent made the change.
- **Rewrite or remove what has become outdated.** A document that only grows with new additions becomes misleading.
- **A new, moved or removed document** gets its line in the README that maps it.

## 5. Checking the Markdown

[markdownlint](https://github.com/DavidAnson/markdownlint) checks Markdown files for common style and syntax issues. In VS Code, install the [markdownlint extension](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) by David Anson from the **Extensions** view (`Ctrl+Shift+X`). It shows the warnings in the file you have open and in the **Problems** panel.

The repo's `.markdownlint-cli2.jsonc` in the root holds the rules, and the extension reads it, so everyone gets the same rules without changing their personal VS Code settings. Every rule is on except MD013, which checks line length and conflicts with one line per paragraph (section 1). If another rule should be turned off, change the configuration and say why in a comment there. Fix the warnings before you commit.

To check every Markdown file at once, run [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) from the repo root. It needs Node.js. People use the extension; AI agents, which do not see its warnings, run this command before they commit Markdown:

```powershell
npx --yes markdownlint-cli2@0.24.0 (git ls-files "*.md")
```

It ends with `Summary: 0 issues in 0 files` when everything passes. The version is pinned so that the result does not change under you; raise it on purpose, in its own change.

Two rules catch most mistakes:

- **Table separator rows have a space on each side of every pipe**: `| --- | --- |`, not `|---|---|` (MD060).
- **Every code block names its language** (MD040). Use `text` for command synopses, folder trees and plain output.

The [rules reference](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md) explains every rule by its number. If the repo also runs the check in a pre-commit hook or a pipeline, say so in its README.
