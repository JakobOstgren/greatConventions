# Decision logs

A decision log is a list of decisions with dates. It feels like a safe place to keep decisions, but it only grows, it repeats what the documentation should say, and few people read it. Read this before you start one. Follow [Writing](Writing.md) for the text.

## Before you start one

Stop and ask:

- **Why is it needed?** If a decision changes how something works, update the documentation instead. The documentation says what applies now, and the pull request and git history say when and why it changed.
- **How long will it live?** Tie it to a bounded piece of work, such as a project or a migration, and close it when that work ends.
- **How long may it get?** If it grows past a screen, its decisions belong in the documentation already.
- **Is it needed at all?** A pull request or a work item often records a decision well enough.

## If you keep one

- **Treat it as a [working document](Working%20documents.md)**, not as documentation: it supports the work while it lasts.
- **Keep each decision short**: the date, what was decided and, once it is done, where the documentation was updated. The reasoning belongs in the pull request or the work item.
- **Close it when the work ends.** Write each decision that still applies into the documentation, and delete the log.
