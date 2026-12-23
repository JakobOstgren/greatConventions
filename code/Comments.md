# Code comments

How to write comments in code, scripts and pipeline definitions. Read it before you add or change a comment. For text outside the code, follow [Writing](../writing/Writing.md).

## Contents

- [1. When to comment](#1-when-to-comment)
- [2. Where the explanation lives](#2-where-the-explanation-lives)
- [3. How to write a comment](#3-how-to-write-a-comment)
- [4. Examples](#4-examples)

## 1. When to comment

- **Comment why, not what.** The code shows what it does. A comment explains what the code cannot: a constraint, a workaround or a deliberate deviation from the obvious solution.
- **Rename before you comment.** If a comment only says what a variable, function or step does, give it a clearer name instead.
- **Leave out the obvious.** Code that reads clearly needs no comment.
- **Docstrings are the exception.** A docstring or help block on a function, class or script describes what it does for someone who calls it: what goes in, what comes out and what errors it raises. Follow the language's standard, such as [PEP 257](https://peps.python.org/pep-0257/) in Python or [comment-based help](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_comment_based_help) in PowerShell. The rules in this document apply to the comments inside the code.

## 2. Where the explanation lives

Each explanation lives in one place, as for [documentation](../writing/Documentation.md#3-where-documentation-lives). A comment, a commit message and a document answer different questions:

| Where | Answers | Example |
| --- | --- | --- |
| Comment | Why does this code look like this? | `# Pinned, see docs/release.md#cli-version` |
| Commit message | Why was this change made? | `build(pipeline): pin the Databricks CLI` |
| `docs/` | Why do we do this, wherever it applies? | Why the CLI version is pinned in every pipeline |

- **Link to the docs when the reason needs more than one or two lines or applies in more than one place.** The comment says what is unusual and links to the section that explains it. Ten pipelines that pin the same tool get ten one-line comments and one explanation.
- **Link to the source for external facts.** A bug, a breaking change or a limit in a tool is explained by its issue, release note or reference page. Link to it instead of retelling it.
- **Keep history in the commit message.** Describe how the code works now, not how it got there, with phrases such as "we used to …" or "changed from X because …".
- **Track plans in the work item tracker.** A temporary workaround or a `TODO` links to the work item that will remove it, instead of describing the plan or a date.

## 3. How to write a comment

- **Keep it to one or two lines.** If you need more, the explanation belongs in the docs, as [section 2](#2-where-the-explanation-lives) describes.
- **Do not repeat values from the code.** A comment such as "0.297.2 is >= 0.248 and < 1.0.0" goes stale the next time someone changes the version, and the code already shows it.
- **Write for the next reader, not the reviewer.** Leave out traces of the change or the conversation behind it, such as "now", "new" or "as discussed".
- **Change or remove a comment in the same change as its code.** A wrong comment is worse than none.
- **AI agents follow the same rules.** An agent does not add comments that explain its own change.

## 4. Examples

| Avoid | Better | Why |
| --- | --- | --- |
| `# Increment the counter` | No comment | It says what the code already shows. |
| `# Changed to v2 because v1 broke on nulls` | `# v2 handles null ids, see <issue link>` | History belongs in the commit message; the reason lives at the source. |
| `# TODO: remove when the firewall is fixed` | `# Temporary, see AB#1234` | The plan lives in the tracker. |

A long comment that explains a reason shared by several pipelines:

```yaml
# Install a pinned Databricks CLI. The agent's pre-baked CLI is v0.244.0,
# which predates the native power_bi_task (added in 0.248.0); an older CLI
# silently drops the power_bi_task field when generating the terraform plan,
# causing "cannot update job: No task defined" on deploy. We pin rather than
# install latest because the current latest (1.x) violates this bundle's
# databricks_cli_version pin (< 1.0.0). 0.297.2 is >= 0.248 and < 1.0.0, and
# matches the version used locally.
```

The same comment after the reason has moved to the docs:

```yaml
# Pinned CLI version, see docs/release.md#cli-version
```
