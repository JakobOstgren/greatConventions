# Tech briefs

A tech brief is a short document that answers one question after a small piece of research, such as whether a new feature can be used without an extra license. It is written for a manager, a colleague or yourself, to be read in one sitting. Follow [Writing](Writing.md) for the text; this document says where a tech brief differs and what it contains.

## Format

- **Keep it short enough to read in full**, about one page. The reader reads all of it, so it needs no summary or conclusion at the top.
- **Leave out the Contents section and heading numbers**, even when the brief has more than three headings. This is an exception to [page structure](Writing.md#2-page-structure) in Writing.
- **Use a few short level-2 headings**, such as "What it does" and "What it costs and requires".

## Content

- **Start with the context, then the scope.** Say what has happened, then which question the brief covers and that it is not a full review. For example: "Microsoft has made several changes to Copilot in Power BI this autumn. This is not a full review; it covers whether Copilot can now be used without connecting it to a Fabric workspace." Do not write that you guess what the reader meant, and do not announce what each section describes.
- **Write for the reader you have.** A technical manager does not need terms explained; see [Explain a term before you rely on it](Writing.md#1-writing-principles).
- **Cover what is new.** What works as before gets one sentence at most, such as "Permissions and row-level security work as for Copilot in reports today."
- **Describe the options without choosing for the reader.** Say what each option gives and what it costs, and leave the judgement to the reader unless they asked for a recommendation.
- **Write from the reader's side.** If the reader works at the customer, do not call their organization "the customer": name it, and use a placeholder such as `[Customer Ltd]` in a draft that will be passed on.
- **Check facts against the primary source**, such as the vendor's documentation, and give a date when it matters, such as when a setting changes. For each link, say what to read in it.

## Structure

A tech brief usually has these sections, in this order. Leave out a section that does not apply.

1. **What it is:** the feature or option, where it is found and its status, such as preview.
2. **What it costs and requires:** licenses, capacity, settings and who has to turn them on.
3. **What it does not cover:** clear up the most likely confusion with something similar. Add a comparison table when two things are easily mixed up, such as the same feature in two products.
4. **Status today and next step:** what has been tried, what the result was and what happens next.
