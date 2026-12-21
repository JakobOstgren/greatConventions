# Writing

How to write clear Markdown documents in your role as a developer: documentation, guides, pull request descriptions and decision papers. Read it before you write something others will read.

## Contents

- [1. Writing principles](#1-writing-principles)
- [2. Page structure](#2-page-structure)
- [3. Technical diagrams with Mermaid](#3-technical-diagrams-with-mermaid)

## 1. Writing principles

- **Say it once, and short.** Write a rule as an instruction in one sentence ("Use lower case."). Add the reason only when it is not obvious and a reader might otherwise undo the rule, in one clause. Do not list in the intro what the headings already show, and do not repeat what another section or document says: link to it. Do not announce what comes next ("There are several ways:"); show it. Leave out what the reader can infer. If a long passage says one thing, say that thing in one or two sentences. Short does not mean skipping the explanation of a term.
- **Keep examples few and mark incomplete lists.** Give two or three examples, the ones that are not obvious. Mark a list or table that is not exhaustive as such.
- **Introduce once, refer later.** A concept or requirement that several sections depend on, such as an API used throughout or the settings a service principal needs, gets its own section early. Later sections refer to it by name, as a link on the words the reference concerns, such as `the [tenant settings](#32-service-principal)`, instead of a separate "see section 3.2". The same applies across documents: if another document already covers something, such as how to run a test and what it showed, say only what the thing is and link to that document for the rest.
- **Every paragraph stands on its own.** Remove traces of the conversation the text came from, such as a "Yes," that answered a question no longer in the text.
- **Do not presume how something will be done.** Write "when the API is called", not "when the scripts run", unless the method is decided.
- **Name the specific thing, and link it the first time.** Write the name of the repository, workflow, file, team, person or product, not the platform, role or product family it belongs to: `example-sales-pipeline`, not "the Azure DevOps repository"; "Alex", not "the platform team"; "Power BI Desktop" or "Power BI Service", not "Power BI". A reader cannot act on a name they have to guess.
- **Give a point in time as date and time, and say who ends an open-ended phase.** Write "at 17:00 on 1 March 2030", not "the evening before". When a phase has no fixed end, name who decides it is over: "until Alex announces that the freeze is lifted".
- **Match the level of detail to the purpose.** An overview of what is possible names the options and their limits, and leaves step-by-step procedures to a guide.
- **Explain a term before you rely on it, if it is new to the reader.** Define a necessary technical term in plain language the first time it appears, and avoid introducing several new terms in the same sentence. For example, explain that a "check" is a rule tested against data before describing how checks are configured or run. Leave out what the intended reader already knows: a manager who works with Power BI does not need to be told what a semantic model is, and a reader who does not know can look it up.
- **Italicize a name the first time you introduce it**, such as the name of a product, feature or license: *Copilot Chat (Basic)*. Write it in plain text after that.
- **Keep a formal document impersonal.** In a document for readers outside the team, such as a whitepaper, write about the subject, not to the reader: do not address the reader as "you", and do not describe them ("written for you who run a data platform"). If the audience matters, name it by role in the introduction: "For heads of data platforms and BI teams." Guides and instructions, which tell the reader what to do, may address the reader directly.
- **Use the words your readers use.** Prefer "chat with the data" to a vendor phrase such as "ask questions in natural language".
- **Stay neutral.** State how things are, without mentioning rumors or who misunderstood what, and without judging an option on the reader's behalf, such as calling it "not a free alternative" when you do not know what the reader is looking for.
- **Link, don't rewrite.** If Microsoft or someone else has already written a good, maintained article or course on a general topic, link to it rather than reproducing it. External documentation gets updated for us; our own content goes stale fast. Tell the reader what each link offers and which to read first, and write your own text only for what is specific to us: our opinions, our setup and our tools. For guidance on technical writing, see Google's [Technical Writing One](https://developers.google.com/tech-writing/one), an introductory course, and its [Developer Documentation Style Guide](https://developers.google.com/style/highlights), a concise reference. Name an API, cmdlet or command and link to its official reference instead of showing an example call, endpoint or HTTP method. Show a parameter only when it decides the result.
- **Check every link and fact** before you publish or send. Never guess a URL: leave the link out or mark it as unchecked. An assessment of a tool or option rests on checked facts, such as price and what it supports, and on what matters in the case at hand.

## 2. Page structure

- After the document title, add a short introduction that helps readers understand the document's purpose and decide whether to continue reading. Put it before the **Contents** section, if the document has one.
- **Start instructions for a group with what will happen.** In a runbook, a change announcement or a preparation guide, first say what changes, when, and what it means for the reader; then list what they must do. Write an obligation with "must", and a step as an instruction.
- **Give a longer document a Contents section and numbered headings.** A document with more than three headings has a **Contents** section linking to its headings, and its headings are numbered hierarchically: `1.`, `1.1`, `1.1.1`, and so on. The document title and the **Contents** heading are not numbered. A short document, such as a pull request description or a [tech brief](Tech%20briefs.md), needs neither.
- **Group under a few level-2 headings** and put the details at level 3. A contents list where every heading has the same weight hides how the document is built.
- Limit headings to four Markdown levels (`####`). If a topic seems to need a fifth level, flatten the structure or split the document.
- Keep the contents links and heading numbers in sync whenever you add, remove, reorder or rename a section.

## 3. Technical diagrams with Mermaid

Use Mermaid when a diagram explains where components live, who does what, or what happens in which order better than prose alone. Introduce the purpose and scope before the diagram. State whether it shows the current setup, an initial rollout, or the target design.

- **Show where things live.** Use named `subgraph` frames for real boundaries such as a repository, branch, runtime, or platform. Give distinct components their own nodes. For example, put the source code and workflow YAML inside the `main` branch, but show environment settings at repository level, outside the branch. Group only as deeply as needed to explain ownership or execution.
- **Distinguish configuration from runtime.** Show settings and policies where they are managed, and show actions where they run. For example, a workflow selects a runner set, a runner instance executes the job, and an OIDC federation policy lives in the target platform. Group requirements with the runtime that needs them, but do not imply that requirements are already installed or verified.
- **Make sequence and dependencies explicit.** Give steps separate nodes when their order or prerequisites differ. For example, check out code and build the package before validating the deployment; point the OIDC dependency at validation, not at checkout or build. Use a solid arrow for the main sequence and a dashed arrow for a dependency if that distinction helps. Label arrows only when the label adds meaning. Do not draw parallel branches for steps that actually happen in sequence.
- **Name people, actions, and destinations plainly.** Prefer `Team member starts the release` to an unexplained role like `Release operator`. Distinguish a validation call from a deployment, and mark where a validation-only run stops. A configuration object is not an approval gate unless it actually blocks the flow.
- **Use shape, color, and line style to explain meaning.** Keep similar objects visually consistent. Do not rely on color alone; use clear labels and add a short legend for non-obvious visual conventions. Mark unverified assumptions in the diagram or its caption, distinguish an agreed design from a live configuration, and say what still needs confirmation.
- **Check the rendered diagram.** Preview it where readers will see it. Check for overlapping headings, crossed arrows, and cramped labels. If nesting makes the flow harder to follow, simplify the layout rather than adding more frames or relying on renderer-specific spacing.
