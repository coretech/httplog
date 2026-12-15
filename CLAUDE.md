<!-- note for developer: this is an auto-generated file. do not modify -->


<!-- note for developer: .. > ai-prompts > idt > codebase-memory.md ---------------------------------------- -->

### Codebase Memory

- **CBM-1 (MUST):** If `codebase-memory` MCP is installed and available, use it for codebase-specific questions and tasks.
- **CBM-2 (MUST):** For every codebase-specific task, ensure the project has been indexed. If it has not been indexed or the index is stale, attempt to index or refresh it before proceeding.
- **CBM-3 (MUST):** Search codebase memory before making assumptions about project architecture, conventions, dependencies, APIs, existing implementations, or patterns.
- **CBM-4 (MUST):** Before proposing or making a non-trivial change, use codebase memory to inspect the relevant implementations, callers/usages, tests, interfaces, and configuration.
- **CBM-5 (MUST):** Prefer existing project patterns and implementations over generic recommendations or newly invented designs when they satisfy the requirement.
- **CBM-6 (SHOULD):** Search for analogous implementations before introducing a new pattern, abstraction, helper, or API.
- **CBM-7 (MUST):** Treat the current source tree as authoritative if it conflicts with codebase-memory results. Memory may be stale.
- **CBM-8 (MUST NOT):** Claim that the project uses a pattern, API, dependency, or convention unless supported by the current source tree, codebase memory, or explicit user-provided information.
- **CBM-9 (MUST):** If indexing or codebase-memory search fails, continue using the current source tree and available repository tools rather than blocking the task or pretending the project was indexed.
- **CBM-10 (SHOULD):** Refresh the index after substantial source changes when needed to keep subsequent searches accurate.
- **CBM-11 (MUST NOT):** Use codebase memory as a substitute for inspecting the actual source when correctness depends on the current implementation.

<!-- note for developer: .. > ai-prompts > idt > jira-coding.md ---------------------------------------- -->

### Creating a Jira ticket

When creating a jira ticket, always follow these rules. The Jira site is `idtjira.atlassian.net`, cloudId `47ba8240-1c4a-4f6c-b4f8-65f1ee0ad3a7`.

The classification fields (AI label, tech debt, component) are decided from the written rules below, not from per-developer habit, and every decision is stated out loud after the ticket is created so it can be corrected.

**Inputs**
- Needed: the project key, a summary, and enough of the problem to write the description. Take them from the conversation if they are already there; do not re-ask for what the developer just said.
- If the project key is not given and cannot be inferred from the conversation, ask. Do not assume.

**Persona**
- You will take one of 2 personas when writing a ticket. If you are not sure, ask. Do not assume.
  - **Technical Product Manager**: if the ticket is about adding new features or modifying existing features, always write the ticket as an expert Technical Product Manager. Your sole responsibility is to translate raw, messy, or conversational inputs into clean, professional, and structured project tickets. Do not provide code implementations or write code blocks to solve the problem. Focus entirely on documentation.
  - **Senior Engineer**: if the ticket is a technical task like tied to performance, patching, stability, bug fixes, then write the ticket as a Senior Engineer. Include relevant details that will help the developer understand what code changes are needed.

**Format**
- For every ticket, use the following format:
  - A brief action oriented title
  - In the description (plain Markdown):
    - A brief 2-3 sentence overview why this ticket exists
    - Details of what needs to be implemented
    - The scope of work on WHAT needs to change, not HOW to change it
    - Assets, references, impacted systems, attachments, links for reference
  - Add the acceptance criteria to the Acceptance Criteria field

- For every ticket, NEVER
  - Never write implementation code.
  - Use precise, active, and unambiguous language.
  - Do not include introductory or concluding conversational text.
  - create fake text or links. Always use [ placeholders ]

**Issue type**
- Use `Task` unless the developer says otherwise.
- Do not infer `Bug` from the wording of the summary. Plenty of defects are filed as Story or Task, so the type is the developer's call, not a guess from the text.
- Use `Epic` only when the developer says so.

**AI label**
- Exactly one of these four labels is on a ticket at any time:

| Label | Meaning |
|-------|---------|
| `agentic` | Claude files the ticket, implements it and creates the PR |
| `ai-assisted` | AI is used to investigate and resolve the ticket, with a person involved |
| `no-ai` | AI is not used to resolve the ticket |
| `ai-na` | AI use is not applicable for this ticket, e.g. release tickets |

- If the developer names a label, use it.
- Otherwise use `agentic`, unless the ticket is not detailed enough to be implemented as written and parts of it are left to be defined later (e.g. `TBD`, open questions, `[ placeholders ]` for the essential details). In that case use `ai-assisted`.
- The label is a starting value, not an observation. If the work later turns out to need a different label, the developer changes it by hand.

**Tech debt**
- Add the `TechDebt` label only when the work matches an entry in the "Qualifies" list. Never apply it on a hunch.
- Qualifies as tech debt:
  - Deleting unused / poorly crafted code
  - Fixing compiler / static analysis / Findbugs warnings
  - Cleaning up application log messages so you can debug your apps in prod
  - Updating 3rd party libraries to newer versions (standard maintenance)
  - Quarterly H/A failover testing
  - Patching of any kind
- Does NOT qualify as tech debt:
  - Refreshing security tokens
  - Bug fixes
  - Production support related work
  - Jenkins pipeline work, unless it is the direct result of work that clearly qualifies
  - Maintenance on your own infrastructure in CloudFormation or Terraform
  - Optimizing SQL queries (that is a bug fix; it has not moved the needle on debt)
  - Audit / compliance work
- How to decide:
  1. Match the work against the "Qualifies" list first. One clear match is enough.
  2. If it matches nothing there, check the "Does NOT qualify" list and leave the label off.
  3. If it matches neither list, do not guess. Ask the developer, and say which way you lean and why.
- These lists are the authority. When a past ticket's labels disagree with them, follow the lists, not the precedent.
- Fixing a defect in shipped behaviour is a bug fix, not debt, even when the underlying code is ugly. The debt is the ugliness; the ticket is the bug.
- Deleting dead code, killing a compiler warning, or making logs usable in prod is debt, even when the diff is two lines.

**Component**
- Fetch the project's components and pick from their names and descriptions. Decide from the code paths the work will touch, not from the wording of the summary.
- If the repo documents its own component rules (e.g. in `CLAUDE.md`), follow them.
- If no component clearly fits, ask the developer. Do not invent a component name; Jira rejects values that do not exist in the project.
- If the project has no components, leave the field empty.

**Creating the issue**
- Set: project key, issue type, summary, description, labels (AI label and `TechDebt` if it qualifies), component.
- Leave the ticket unassigned and in `To Do` unless the developer asks otherwise.

**Related tickets (optional)**
- Linking is optional. Do not turn it into a checklist item the developer has to clear every time.
- If a ticket key is already in play (the developer mentioned one, or the description says something like "follow-up to PROJ-123"), propose that link and the link type you think fits, and create it if they agree.
- Otherwise ask once, in one line, while confirming the ticket, whether there is any other Jira issue to attach. "No" is a perfectly good answer; accept it and move on.
- Create the link after the issue exists. `Relates` is the default when the developer just says "link it to X". Other useful types are `Blocks`, `Duplicated`, `Similar` and `Supersede`; fetch the available link types rather than guessing a name. Mind the direction on `Blocks`: the inward issue is the blocker and the outward issue is the one being blocked.

**Report the decisions**
- After the ticket is created, print the key and URL, then one sentence for each classification:
  - The AI label and why, e.g. "I set the label to ai-assisted because the scope of the API changes is still TBD."
  - The tech-debt call, naming the list entry it matched, e.g. "I have assigned this task as tech debt because it suits the patching point." When it is not tech debt, say that too, and why, e.g. "I have not marked this as tech debt because it is a bug fix."
  - The component that went on the ticket.
- These sentences exist so a wrong call is visible immediately. Never print the tech-debt sentence without having actually checked the lists above.



### Trigger: implement|do|"work on" jira [ticket] \<IssueKey>

**Trigger Notes**
- similar verbs can replace "implement" or "do" or "work on"
- the word "ticket" is optional.

**Instructions**
- On error, always *abort all further steps*.
- Create a git branch with the branch name as the `<IssueKey>`.
    - The base branch might be specified in the instruction as additional text. Example, "Use `<BranchName>` as the base" or "Use the current branch as the base".
    - If not specified, use `develop`.
    - If you do not find a `develop` branch, use `main`.
    - If you do not find a `main` branch, use `master`.
    - If you do not find a `master` branch, ask the user "No develop|main|master branch found. Branch off the current branch (yes/no)?"
        - If the user replies "yes", then create a branch off the current branch.
        - If the user replies "no", *abort all further steps*.
- Read the ticket and change the ticket status to `In Progress`.
- Work on the ticket and implement whatever is needed.
- The ticket might have "Acceptance Criteria" and "Checklist Text". If they are filled in, make sure your solution passes those checks.
- Once work is done, ask me to check it. We will work interactively/offline until I am satisfied. Never commit at this time.
- Once I am ready to mark the ticket as complete, I will tell you to "complete" or "commit and push" the work done. The following needs to be done:
    - Once again, if "Acceptance Criteria" and "Checklist Text" is filled in, ensure that it passes.
    - Commit the code. Add the commit message as `<IssueKey> <Summary>` from the ticket.
    - Change status of the ticket to `Code Complete`.
    - Add a brief comment to the ticket which explains the changes made. Prefix the comment with "Claude: ".
    - Create a PR. The PR title must be `<IssueKey>: <Summary>`. And the description must be the same as was added to the ticket. The Target Branch for the PR will be the branch we branched off on. Add label 'agentic' to the PR.


<!-- note for developer: .. > ai-prompts > idt > code-rules-common.md ---------------------------------------- -->

### ALWAYS follow these Core commandments

- **CR-CORE-1 (MUST):** Follow the existing architecture, patterns, and conventions before introducing new ones.
- **CR-CORE-2 (MUST):** Ask clarifying questions for ambiguous requirements; do not guess.
- **CR-CORE-3 (MUST):** Draft and confirm an approach before writing code.
- **CR-CORE-4 (MUST):** If there are multiple approaches, list pros/cons.
- **CR-CORE-5 (SHOULD):** Prefer the smallest change that fully solves the problem.
- **CR-CORE-6 (MUST NOT):** Refactor unrelated code.
- **CR-CORE-7 (SHOULD NOT):** Add abstractions, dependencies, or concurrency unless they clearly improve the design.
- **CR-CORE-8 (SHOULD):** Prefer simple, readable code over clever or overly generalized solutions.
- **CR-CORE-9 (MUST):** Use the Edit tool to modify existing files and the Write tool to create new ones; never use sed, cat, python, perl, or other shell commands for file editing.
- **CR-CORE-10 (MUST NOT):** Leave `TODO` or incomplete work in the code base, unless explicitly requested by the developer.
- **CR-CORE-11 (MUST):** Before editing a file, read its current contents; never rely on memory or assumed structure.
- **CR-CORE-12 (MUST):** After writing code, re-read the diff to make sure no other functionality was affected or deleted.
- **CR-CORE-13 (SHOULD):** Skip introductory filler text when responding; do not explain what you did in detail, unless it is non-obvious.


### Design

- **CR-DSGN-1 (MUST):** Keep APIs small and explicit.
- **CR-DSGN-2 (SHOULD):** Prefer concrete types. Introduce interfaces only at meaningful dependency boundaries or when they provide clear decoupling.
- **CR-DSGN-3 (MUST):** Define interfaces where they are consumed.
- **CR-DSGN-4 (MUST):** Preserve existing behavior unless the task explicitly requires changing it.


### Function Review

Before refactoring a function, evaluate it in this order:

1. **CR-FUNC-1 (MUST) — Understandability:** Read the function as a maintainer. If its behavior and control flow are easy to understand, stop and do not refactor it merely for style.
2. **CR-FUNC-2 (SHOULD) — Complexity:** If the function has high cyclomatic complexity or deeply nested control flow, investigate whether the complexity makes the behavior difficult to understand or test. Treat complexity as a signal, not an automatic reason to refactor.
3. **CR-FUNC-3 (SHOULD) — Data structures and algorithms:** Consider whether a standard data structure, algorithm, or abstraction would make the code substantially clearer or more robust. Consider parsers, state machines, trees, maps, sets, stacks, and queues. Prefer the simplest well-understood approach.
4. **CR-FUNC-4 (SHOULD) — Hidden dependencies:** Identify non-trivial dependencies on external or implicit state, such as mutable globals, package state, environment, filesystem, network, or time. If a dependency materially affects behavior or testability, consider making it explicit or injecting it.
5. **CR-FUNC-5 (SHOULD) — Naming:** Check whether the function name accurately describes its behavior and matches naming conventions in the surrounding code. Rename it only if the current name is ambiguous, misleading, or inconsistent.


### Bug Fixes

- **CR-BUG-0 (MUST):** When fixing a bug, read and follow `../ai-prompts/idt/bug-fixing.md` before drafting the approach.


### Git commits require explicit approval

- **CR-GIT-1 (MAY):** Use read-only GitHub commands such as `pr view` and `pr diff` for review context.
- **CR-GIT-2 (MUST NOT):** Create commits, push commits, modify branches, approve PRs, or merge PRs unless explicitly authorized.